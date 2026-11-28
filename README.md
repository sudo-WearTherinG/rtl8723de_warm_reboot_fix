# How I Tracked Down the RTL8723DE Warm-Reboot Bug

## It started with a question.

I had been dealing with a frustrating problem with the Realtek RTL8723DE combo adapter.

After a warm reboot, Wi-Fi and Bluetooth would become unavailable. But if I completely shut down the laptop and turned it back on, both interfaces would come back.

That made me stop and think.

**Why don't they come back after a reboot, but they come back after a cold boot?**

It was an easy question to ask after observing the behaviour. But finding the answer was another story.

My immediate suspicion was that the device was getting stuck in a bad state during a warm reboot. I thought the problem had to be somewhere in the way Wi-Fi and Bluetooth were being powered down.

I had to narrow it down.

## First, I started turning things off.

I wanted to see which interface was involved, so I started testing different combinations.

I turned Wi-Fi OFF & Bluetooth ON and rebooted.

Neither Wi-Fi nor Bluetooth came back.

Now I had fewer possibilities.

Either I needed to turn both Wi-Fi and Bluetooth off before rebooting, or turning off Bluetooth alone would be enough.

I wanted to be sure, so I turned both off and rebooted.

Both came back working.

Then I tried something else. Just to be sure.

I left Wi-Fi enabled, turned Bluetooth off, and rebooted.

Both interfaces were detected again after the warm reboot. Wi-Fi still needed to be turned on manually using the UI switch. Bluetooth sometimes came back enabled, while other times I had to enable it myself.

I smiled.

**Gotcha.**

At that point, Bluetooth was clearly involved in the behaviour, but I couldn't conclude that Bluetooth was the only problem. Because this is Linux we're talking about.

## The first workaround

My next thought was simple: what if I unloaded the Bluetooth driver before shutdown?

I wrote a systemd service to unload `btusb` before the system entered its poweroff or reboot sequence.

I tested it, but Bluetooth alone wasn't enough to reliably solve the problem.

I don't remember every intermediate test result clearly now, but I remember where my thinking went next.

**What if Wi-Fi also wasn't shutting down properly?**

After all, both interfaces belonged to the same combo adapter. They used different host interfaces, but shared hardware resources.

Maybe the Bluetooth driver wasn't the only one leaving the device in a bad state. Maybe the Wi-Fi shutdown path was incomplete too.

So I modified the systemd service again.

This time, I unloaded both Bluetooth and Wi-Fi:

```bash
modprobe -r btusb
modprobe -r rtw88_8723de
```

I rebooted.

Both interfaces came back.

And I remember saying to myself:

**LOL. Bug? Me? I crush it.**

Well, not quite.

## It worked, but something wasn't right.

I posted the workaround on Reddit.

Got the usual Reddit response: "That's not a real fix mate. It's just a workaround. The kernel should handle this properly." You know, the typical Reddit behaviour: someone jumping in to point out a flaw.

That person pointed out something I already knew deep down: this wasn't a proper fix. The kernel drivers should be responsible for shutting down the hardware correctly. Users shouldn't have to rely on a systemd service to unload drivers before every reboot.

Not everyone is going to come across this workaround script. Over time, people will keep running into the same issue with older hardware, while this workaround remains buried somewhere on the internet.

That's the real problem with relying on a workaround instead of fixing the underlying issue.

Fair enough. He had a point. I agreed, but I wasn't satisfied with stopping there.

The workaround proved useful, but it wasn't enough for me.

I had already seen that unloading both drivers worked, while unloading Bluetooth alone didn't reliably work.

So I asked myself another question:

**Why wasn't unloading Bluetooth enough?**

My immediate suspicion was that something was missing from the Wi-Fi shutdown sequence. And perhaps the Bluetooth shutdown path had its own problems too.

That was the point where I stopped looking for another userspace workaround and started looking inside the kernel.

## Then the real investigation began.

I started reading the Linux kernel source, particularly the `rtw88` driver and its PCI shutdown implementation.

I wanted to understand exactly what happened when the system shut down.

The more I looked, the more I focused on power-state transitions.

The Wi-Fi shutdown path wasn't explicitly entering IPS before the PCI device was moved into D3hot.

That caught my attention.

What if the Wi-Fi MAC wasn't going through its proper power-down sequence before the PCI device entered D3hot?

In the past I had already noticed some MAC-related messages in the terminal logs before I started writing patches. I didn't know exactly what they meant yet, but they gave me another reason to look more closely at the power-down sequence.

My first approach was to handle the power-down manually. I changed the relevant power flags, called `rtw_power_off()`, and disabled PCI interrupts to make sure the Wi-Fi MAC was properly powered off before the PCI device entered D3hot.

This was the core of my first patch (v1):

```c
mutex_lock(&rtwdev->mutex);
if (test_bit(RTW_FLAG_POWERON, rtwdev->flags)) {
        clear_bit(RTW_FLAG_RUNNING, rtwdev->flags);
        clear_bit(RTW_FLAG_FW_RUNNING, rtwdev->flags);
        rtw_power_off(rtwdev);
        clear_bit(RTW_FLAG_POWERON, rtwdev->flags);
} else {
        rtw_hci_link_ps(rtwdev, false);
}
mutex_unlock(&rtwdev->mutex);

rtw_pci_disable_interrupt(rtwdev, rtwpci);
```
I submitted this as my first patch (v1).

During the review, Ping-Ke Shih, the rtw88 maintainer, suggested using the existing `rtw_enter_ips()` function instead of manually handling the power-down sequence.

That made sense. The driver already had a mechanism for entering Idle Power Save (IPS), so there was no need to manually recreate parts of that sequence.

Ping-Ke also pointed me to two existing commits:

- `05202746ed70` ("rtw88: 8723d: Add shutdown callback to disable BT USB suspend"), which was intended to address the problem I encountered.
- `44492e70adc8` ("rtw88: pci: Power cycle device during shutdown"), which introduced the PCI transition to `PCI_D3hot`.

He suggested testing whether reverting either commit individually or both together would change the behaviour.

I tested the revised approach while keeping both commits intact. I then explained how those commits handled USB suspend and PCI power cycling, and why I believed an explicit IPS transition was still needed to properly power down the Wi-Fi MAC before entering `PCI_D3hot`.

Following his suggestion, I revised the patch to use `rtw_enter_ips()` before putting the PCI device into D3hot.

The proposed sequence became:

```c
mutex_lock(&rtwdev->mutex);
rtw_enter_ips(rtwdev);
mutex_unlock(&rtwdev->mutex);

pci_set_power_state(pdev, PCI_D3hot);
```

Look how sexy that code looks. That became the basis of my Wi-Fi driver-level patch.

I tested this alongside my Bluetooth shutdown/autosuspend patch, since both interfaces share the same hardware and their shutdown behaviour could affect each other.

I tested three scenarios, performing three consecutive test runs for each:

- Cold boot: Wi-Fi and Bluetooth both working.
- Warm reboot with Wi-Fi and Bluetooth enabled.
- Warm reboot after turning Bluetooth off mid-session while keeping Wi-Fi enabled.

This resulted in 9 planned test runs. Due to unexpected power cuts during testing, I had to repeat some tests, bringing the total to 13 reboots.

All three worked. I also checked that the previous `-16` MAC power-on timeout and `-71` USB enumeration error were gone.

### The Bluetooth side needed attention too

The Wi-Fi side wasn't the only thing I had to look at. Bluetooth uses a completely different driver path, even though both interfaces belong to the same RTL8723DE combo adapter.

After spending time digging through the Wi-Fi shutdown code, I started looking into `btusb` as well.

I found two things that caught my attention: USB runtime autosuspend and the fact that `btusb` didn't have a `.shutdown` callback.

My investigation pointed to a possible problem where the Bluetooth USB interface could enter L2/D2 suspend while the PCIe Wi-Fi side was still active. I also noticed that the Bluetooth controller wasn't being properly cleaned up during system shutdown.

The idea was to address USB autosuspend behaviour for the RTL8723DE and add a `.shutdown` callback to reset the controller and stop its USB traffic during shutdown.

I submitted this one separately to the Linux Bluetooth mailing list. The Wi-Fi and Bluetooth fixes were targeting two different drivers, so keeping them separate made more sense. And because of other main reason.

The automated CI checks came back with all 12 tests passing. At least that part went smoothly. It wasn't proof that the patch worked on every machine, or that it would be accepted upstream, but it was another step forward.

## From a workaround to kernel patches

What started as a simple reboot experiment had turned into an investigation of two kernel drivers.

The systemd workaround helped me narrow down the problem. But the actual goal was always to get the kernel to handle the hardware properly.

I put my laptop through more than 200 reboot cycles, testing every code change with different Wi-Fi and Bluetooth state combinations every time I made changes to the patch.

And yes, this was my personal laptop. I didn't have a spare machine sitting around for testing. Every time I changed something, I had to risk breaking the very machine I used every day.

Let's just say I got a little nervous every time I rebooted it.

I also submitted the patches to the upstream Linux mailing lists.

The Wi-Fi patch was revised after feedback from the rtw88 maintainer, who suggested using the existing IPS mechanism.

That feedback helped me move towards a cleaner implementation.

## Looking back

The funny part is that the investigation started with a very simple question:

**Why does the hardware work after a cold boot but fail after a warm reboot?**

I didn't have the answer when I asked it.

I just had an observation, a suspicion that the device was getting stuck in a bad state, and a few possibilities I wanted to eliminate.

One experiment led to another. The workaround exposed something worth investigating. And that investigation eventually took me into the kernel source.

I wasn't satisfied with making the problem disappear through a systemd service. I wanted to understand why it happened in the first place and fix the shutdown behaviour where it belonged.

That's how I went from unloading two drivers before rebooting to writing kernel patches for both sides of the RTL8723DE combo adapter.

But one question still bothers me: how did this issue remain unresolved for so many years? The RTL8723DE dates back to at least 2016, and reports of Wi-Fi failing after a warm reboot go back to September 2018.

Two possible explanations make sense to me. Maybe developers didn't have this exact chip to reproduce the issue. And maybe users simply got tired of dealing with it and replaced the card with something better.

But if that was the case, why couldn't a kernel developer spend a few bucks to get an RTL8723DE adapter and investigate the issue? Instead, this bug remained around for 9-10 years, potentially addressed by roughly 50 lines of changes across two files.

## The patches and installation guide (Kernel Modifications.)

I put the kernel-level driver changes and installation instructions in a GitHub repository:

[linux-rtl8723de-driver-patch](https://github.com/sudo-WearTherinG/linux-rtl8723de-driver-patch)

The repository includes an installation script with rollback support, the required source files, prerequisites, a manual guide for applying the changes to future kernel versions, and an interactive web guide.

---

*The patches are submitted for upstream review. The testing so far has been performed on my own RTL8723DE-equipped laptop, so broader hardware validation and maintainer review are still needed.*
