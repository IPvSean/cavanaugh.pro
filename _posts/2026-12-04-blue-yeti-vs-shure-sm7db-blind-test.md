---
layout: post
title: "I Spent $760 on a New Microphone Setup. Blind Listeners Kept Choosing My Blue Yeti."
date: 2026-12-04
subtitle: "My co-workers and ChatGPT kept picking the Yeti. Muse picked the Shure."
tags: [audio, microphones, content-creation, experiment]
---

<div class="post-with-short">
<div class="post-with-short-copy" markdown="1">

I already owned a [Blue Yeti](https://a.co/d/08b9shP6) USB microphone. I bought it on January 18, 2024 for about $130. As of December 2026, the same listing is down around [$69.99 before tax](https://a.co/d/03OdSBVK). It had been good enough for technical videos, demos, meetings, and voiceover work for a long time.

Then I decided I wanted "better audio."

So I bought the setup that every content-creator thread seems to recommend eventually:

- [Shure SM7dB Dynamic Vocal Mic with Preamp for Streaming](https://a.co/d/0aku9v2y), $493.43 including tax
- Motu M2 2x2 USB-C Audio Interface with XLR-XLR Cable Bundle, $214.95 including tax
- [Heavy Duty Desk Mic Stand](https://a.co/d/0eFJmL8B) for the SM7dB, $51.57 including tax, because the Shure does not come with a stand

That is about $760 after tax for the new setup, versus the much cheaper USB condenser already sitting on my desk.

I expected an obvious upgrade. That is not what happened.

The weirdest part was not that ChatGPT picked the Yeti. It described why it preferred one recording, assumed that recording must be the Shure, and was wrong.

</div>
<div class="post-with-short-media">
  <div class="video-embed video-embed-short">
    <iframe src="https://www.youtube.com/embed/v99ISXD29CM" title="Blue Yeti vs Shure SM7dB blind test Short" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
  </div>
  <p class="post-with-short-caption">Desk-side version of the story</p>
</div>
</div>

## The first disappointment

My first comparison was over Google Meet. I switched between the Yeti and the SM7dB while talking with a co-worker and asked what he heard.

He could barely tell a difference.

That surprised me, but it also felt incomplete. Meet can apply processing and encodes the audio for a call, so I did not consider it a useful environment for judging subtle microphone differences.

So I moved to local recordings.

## The SM7dB + MOTU setup

The interface was the Motu M2 2x2 USB-C Audio Interface with XLR-XLR Cable Bundle. Ordered December 1, 2026 for $214.95 including tax:

![Amazon order for Motu M2 2x2 USB-C Audio Interface with XLR-XLR Cable Bundle, $214.95 including tax](/assets/images/motu-m2-amazon-order.png)

The SM7dB went into input 1 of the MOTU M2 over XLR.

I enabled 48V phantom power on the MOTU so the SM7dB's internal active preamp had power. The SM7dB's internal preamp was enabled, not bypassed. I spoke into the correct end of the microphone, through the large foam windscreen, about 3 to 4 inches from my mouth. The Blue Yeti was in cardioid mode from the same position. Gain on the MOTU was set to a reasonable recording level without intentional clipping.

![Desk recording position with the Shure SM7dB on a boom arm and the Blue Yeti beside it](/assets/images/sm7db-yeti-desk-setup.jpg)

The SM7dB has physical switches on the rear panel. In the tables below, **up**, **down**, **left**, and **right** mean the switch position as seen with the logo readable, matching the photo. I am not using bare "on/off," because that was too easy to misread.

### What the SM7dB toggles do

Per [Shure's SM7dB documentation](https://www.shure.com/en-US/products/microphones/sm7db):

- **Top left = bass roll-off.** Up / flat keeps the full low end. Down cuts some bass and rumble. Shure notes this can help reduce HVAC, traffic, and similar low-frequency noise.
- **Top right = presence boost.** Down / flat is the normal response. Up adds some upper-mid presence, which can make speech sound brighter and clearer.
- **Bottom left = preamp / bypass.** Right, toward "preamp," activates the SM7dB's built-in preamp. Left is bypass.
- **Bottom right = +18 / +28 dB.** This sets how much clean gain the built-in preamp adds. Shure recommends **+28 dB** for podcasting and quiet spoken vocals, and **+18 dB** for louder voices or sources.

<img class="post-img-narrow" src="/assets/images/shure-sm7db-controls.jpg" alt="Shure SM7dB rear controls showing bass switch down, presence switch up, preamp engaged at +28 dB">

That photo is the Round 5 Shure configuration:

| Switch | Position | Effect |
| --- | --- | --- |
| Top left (bass roll-off) | Down | Cuts some bass / rumble |
| Top right (presence boost) | Up | Adds upper-mid presence |
| Bottom left (preamp / bypass) | Right | Built-in preamp engaged |
| Bottom right (preamp gain) | +28 dB | Higher clean gain for quiet speech |
| 48V phantom power on the MOTU | On | Powers the SM7dB active preamp |

Rounds 1 and 2 used bass up (full low end) and presence up. Rounds 3 and 4 used bass up / flat again on purpose, to see whether keeping more low end would make the Shure sound richer. Round 5 used bass down. Where presence and preamp gain were logged, presence was up and the preamp stayed right at +28 dB. Per-round tables are under each play-along reveal.

I recorded inbound audio with Camtasia. No special audio-enhancement processing was the point of the experiment. Camtasia was just the capture path for both microphones. For the MOTU M2 path, macOS Audio MIDI Setup showed the interface running at 48,000 Hz with 2-channel 24-bit integer audio:

![MOTU M2 in Audio MIDI Setup at 48,000 Hz, 2 ch 24-bit Integer](/assets/images/motu-m2-audio-midi-setup.png)

The spoken material was the same kind of technical narration I actually record for work. Each take was a separate script reading rather than a live A/B switch mid-sentence, so delivery varied a little from take to take.

Then I asked more than one kind of listener to compare them blind:

- ChatGPT, running GPT-5.6 Sol, as a subjective listener choosing which take sounded better
- Co-workers over Slack, without telling them which microphone was which
- Muse, which also looked at spectrum and noise measurements

The labels stayed disguised: Mic 1 vs. Mic 2, Mic A vs. Mic B, Frodo vs. Bilbo, SEALs vs. Delta Force. Identities came only after a preference was chosen.

## Play along

<div class="mic-play-prompt" markdown="1">

**Put on headphones.** Listen to each pair, pick a winner, then open that round's reveal if you want the microphone identities and SM7dB switch positions. When you are done with the rounds, open the listener results below.

</div>

### Round 1: Mic 1 vs. Mic 2, Take A

<div class="mic-ab">
  <div class="mic-ab-card">
    <strong>Mic 1</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic1-test1.m4a">Your browser does not support the audio element.</audio>
  </div>
  <div class="mic-ab-card">
    <strong>Mic 2</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic2-test1.m4a">Your browser does not support the audio element.</audio>
  </div>
</div>

<details class="mic-round-reveal">
<summary>Reveal which mic was which</summary>
<div class="mic-round-reveal-body" markdown="1">

- **Mic 1:** Shure SM7dB
- **Mic 2:** Blue Yeti

| Switch | Position | Effect |
| --- | --- | --- |
| Top left (bass roll-off) | Up | Flat / full low end |
| Top right (presence boost) | Up | Adds upper-mid presence |
| Bottom left (preamp / bypass) | Right | Built-in preamp engaged |
| Bottom right (preamp gain) | +28 dB | Higher clean gain for quiet speech |
| 48V phantom power on the MOTU | On | Powers the SM7dB active preamp |

</div>
</details>

### Round 2: Mic 1 vs. Mic 2, Take B

Same labels, different script reading. This is also the pair Muse analyzed.

<div class="mic-ab">
  <div class="mic-ab-card">
    <strong>Mic 1</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic1-test2.m4a">Your browser does not support the audio element.</audio>
  </div>
  <div class="mic-ab-card">
    <strong>Mic 2</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic2-test2.m4a">Your browser does not support the audio element.</audio>
  </div>
</div>

<details class="mic-round-reveal">
<summary>Reveal which mic was which</summary>
<div class="mic-round-reveal-body" markdown="1">

- **Mic 1:** Shure SM7dB
- **Mic 2:** Blue Yeti

| Switch | Position | Effect |
| --- | --- | --- |
| Top left (bass roll-off) | Up | Flat / full low end |
| Top right (presence boost) | Up | Adds upper-mid presence |
| Bottom left (preamp / bypass) | Right | Built-in preamp engaged |
| Bottom right (preamp gain) | +28 dB | Higher clean gain for quiet speech |
| 48V phantom power on the MOTU | On | Powers the SM7dB active preamp |

</div>
</details>

### Round 3: Frodo vs. Bilbo

This is the round where I kept the SM7dB bass switch up / flat on purpose, to see whether keeping more low end would make the Shure sound richer.

<div class="mic-ab">
  <div class="mic-ab-card">
    <strong>Frodo</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic-frodo.m4a">Your browser does not support the audio element.</audio>
  </div>
  <div class="mic-ab-card">
    <strong>Bilbo</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic-bilbo.m4a">Your browser does not support the audio element.</audio>
  </div>
</div>

<details class="mic-round-reveal">
<summary>Reveal which mic was which</summary>
<div class="mic-round-reveal-body" markdown="1">

- **Frodo:** Blue Yeti
- **Bilbo:** Shure SM7dB

| Switch | Position | Effect |
| --- | --- | --- |
| Top left (bass roll-off) | Up | Flat / full low end |
| Top right (presence boost) | Up | Adds upper-mid presence |
| Bottom left (preamp / bypass) | Right | Built-in preamp engaged |
| Bottom right (preamp gain) | +28 dB | Higher clean gain for quiet speech |
| 48V phantom power on the MOTU | On | Powers the SM7dB active preamp |

</div>
</details>

### Round 4: SEALs vs. Delta Force

SEALs is the corrected take after I accidentally uploaded the same file twice once. Like Round 3, this was another try with bass roll-off off / flat, to see whether keeping more low end would make the Shure sound richer.

<div class="mic-ab">
  <div class="mic-ab-card">
    <strong>SEALs</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic-seals.m4a">Your browser does not support the audio element.</audio>
  </div>
  <div class="mic-ab-card">
    <strong>Delta Force</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/mic-deltaforce.m4a">Your browser does not support the audio element.</audio>
  </div>
</div>

<details class="mic-round-reveal">
<summary>Reveal which mic was which</summary>
<div class="mic-round-reveal-body" markdown="1">

- **SEALs:** Blue Yeti
- **Delta Force:** Shure SM7dB

| Switch | Position | Effect |
| --- | --- | --- |
| Top left (bass roll-off) | Up | Flat / full low end |
| Top right (presence boost) | Not logged | — |
| Bottom left (preamp / bypass) | Right | Built-in preamp engaged |
| Bottom right (preamp gain) | Not re-logged | — |
| 48V phantom power on the MOTU | On | Powers the SM7dB active preamp |

</div>
</details>

### Round 5: Cedar vs. Oak

A later take with photographed SM7dB switch positions. This is the one with bass roll-off down.

<div class="mic-ab">
  <div class="mic-ab-card">
    <strong>Cedar</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/round5-shure-sm7db.m4a">Your browser does not support the audio element.</audio>
  </div>
  <div class="mic-ab-card">
    <strong>Oak</strong>
    <audio controls preload="metadata" src="/assets/audio/mic-test/round5-blue-yeti.m4a">Your browser does not support the audio element.</audio>
  </div>
</div>

<details class="mic-round-reveal">
<summary>Reveal which mic was which</summary>
<div class="mic-round-reveal-body" markdown="1">

- **Cedar:** Shure SM7dB
- **Oak:** Blue Yeti

| Switch | Position | Effect |
| --- | --- | --- |
| Top left (bass roll-off) | Down | Cuts some bass / rumble |
| Top right (presence boost) | Up | Adds upper-mid presence |
| Bottom left (preamp / bypass) | Right | Built-in preamp engaged |
| Bottom right (preamp gain) | +28 dB | Higher clean gain for quiet speech |
| 48V phantom power on the MOTU | On | Powers the SM7dB active preamp |

</div>
</details>

<details class="mic-reveal">
<summary>Reveal what the listeners chose</summary>
<div class="mic-reveal-body" markdown="1">

## ChatGPT went 4 for 4 for the Yeti

Rounds 1 through 4 are the four valid blind comparisons I ran with GPT-5.6 Sol. Across all of them, it independently selected the Blue Yeti. Round 5 was recorded later with photographed switch settings for readers; it is not part of that 4-for-4 ChatGPT tally.

Co-workers listening over Slack landed in the same place. One of them did not need a long write-up. Frodo won "by a mile."

<div class="mic-verdict">
  <p>ChatGPT preferred the Yeti. The Slack listeners preferred the Yeti. I preferred the Yeti. Muse preferred the Shure.</p>
  <p class="mic-verdict-note">More on Muse below.</p>
</div>

In an early test, ChatGPT selected one sample as sounding fuller, smoother, more controlled, and more polished. Then it guessed that the preferred recording was probably the SM7dB.

It was wrong. The recording it preferred was the Blue Yeti.

Expectation favored the expensive Shure. Blind preference favored the Yeti. When GPT-5.6 Sol described the sample that later turned out to be the Yeti, it used language like more open, clearer, more natural, better articulation, fuller or more pleasing on my particular voice. Those are listening impressions, not lab results. The useful part is the consistency.

Changing the SM7dB EQ story did not flip it. For Frodo vs. Bilbo I kept bass roll-off up / flat for full low end. GPT-5.6 Sol still preferred Frodo, which was the Yeti. A co-worker listening blind over Slack landed in the same place:

![Slack message preferring Frodo over Bilbo, with the reveal that Frodo was the Yeti and the Shure had bass roll-off off](/assets/images/mic-test-slack-frodo-bilbo.png)

There was also an invalid SEALs vs. Delta Force attempt where I accidentally supplied the same audio twice. ChatGPT correctly detected the duplicates, so that comparison was discarded. After I supplied the correct SEALs recording, it still preferred the Yeti. For that corrected Round 4, bass was up / flat again, with the internal preamp engaged and 48V phantom on. Presence and exact preamp gain were not re-logged. The ChatGPT / Slack preference on Rounds 1 through 4 still favored the Yeti.

## But the measurements told a different story

Not everyone agreed.

I also had Muse analyze the Mic 1 vs. Mic 2 Take B recordings. Muse preferred Mic 1, and said it was not especially close on the measurements.

| Measurement | Mic 1 | Mic 2 |
| --- | --- | --- |
| Signal-to-noise | about 39.6 dB | about 37.3 dB |
| Quiet parts below full scale | about -57 dB | about -54 dB |
| Low end below 100 Hz | flatter / more controlled | about 9 dB more energy |
| Presence, roughly 3 to 6 kHz | stronger | about 3 dB down |

Levels were basically the same. Neither take clipped.

Muse's read was tonal as much as technical. Mic 2 sounded warmer and boomier, with more low-end rumble. Mic 1 sounded flatter through the mids with more presence, which is where speech clarity lives. Muse also flagged a caveat: the takes were recorded separately, so some of Mic 2's extra low end could have been proximity effect if that microphone ended up closer to my mouth.

When I revealed the identities, Mic 1 was the Shure SM7dB and Mic 2 was the Blue Yeti.

That is the intellectual heart of this experiment. Preferred sound and technically cleaner recording were not the same vote. The Yeti sounds warmer and fuller, and a lot of ears hear that as better right away. Muse weighted noise floor and low-end rumble more heavily, and on those measures the SM7dB won.

## One hypothesis, and what would test it

This does not establish that the Blue Yeti is technically superior to the Shure SM7dB. The SM7dB still has real advantages: room rejection, close-mic behavior, XLR connectivity, rugged construction, a built-in active preamp, and suitability for noisier environments. The MOTU M2 did not look like an obvious weak link either. I did not hear obvious clipping, distortion, or excessive preamp noise that explained the result.

One hypothesis is that I prefer the condenser presentation on my voice. The Yeti is a condenser. The SM7dB is a dynamic broadcast microphone with a darker, more controlled presentation. I have not established that condenser-vs-dynamic is the reason. That is actually what makes a follow-up useful.

I am considering returning the SM7dB. Before I do, Muse had two practical suggestions:

1. Try one more SM7dB take really close, about two inches, slightly off axis. The SM7 can sound thin and dull from even a few inches too far.
2. If I keep testing XLR at all, try one condenser rather than another dynamic. A microphone such as the RØDE NT1 is one possible candidate.

Testing an XLR condenser against the Yeti would tell me whether the condenser presentation is actually what I prefer, or whether the Yeti just happens to suit my voice and room. If an XLR condenser consistently wins, the SM7dB may simply have been the wrong microphone for me. If the Yeti wins again, I will probably return the MOTU as well.

## The short version

This was not a scientific microphone shootout. One speaker, one office, a mix of ChatGPT, Slack co-workers, and Muse, and more than one SM7dB EQ setting. The conclusion is not "the Blue Yeti is better than the Shure SM7dB."

The useful conclusion is narrower: in my actual recording environment, with my voice, most blind listeners preferred the microphone I already owned. Muse preferred the Shure when it weighted noise floor and low-end rumble more heavily. Preferred and cleaner on paper are not always the same thing.

If you are thinking about upgrading because you saw someone with a big broadcast mic on YouTube:

1. Test in the environment where you actually record.
2. Record the kind of material you actually publish.
3. Hide the brand names from whoever is listening, including yourself if you can.
4. Expectation bias is real.
5. Technical reputation and subjective preference are not the same thing.

Don't buy the microphone that is supposed to sound better.

Buy the microphone that actually sounds better on you.

</div>
</details>
