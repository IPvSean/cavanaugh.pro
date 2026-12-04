---
layout: post
title: "I Spent $700 on a Broadcast Mic. A Blind Listener Kept Choosing My Blue Yeti."
date: 2026-12-04
subtitle: "Four A/B tests, zero Shure wins, and why I am not ready to declare a winner yet"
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

I expected an obvious upgrade.

That is not what happened.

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

That surprised me, but it also felt incomplete. Meet is doing all kinds of processing and compression. If two microphones get squeezed through the same conference-call sausage factory, of course they might start sounding similar. Meet was not a fair test.

So I moved to local recordings.

## The SM7dB + MOTU setup

The interface was the Motu M2 2x2 USB-C Audio Interface with XLR-XLR Cable Bundle. Ordered December 1, 2026 for $214.95 including tax:

![Amazon order for Motu M2 2x2 USB-C Audio Interface with XLR-XLR Cable Bundle, $214.95 including tax](/assets/images/motu-m2-amazon-order.png)

The SM7dB went into input 1 of the MOTU M2 over XLR.

I enabled 48V phantom power on the MOTU so the SM7dB's internal active preamp had power. The SM7dB's internal preamp was enabled, not bypassed. I spoke into the correct end of the microphone, through the large foam windscreen. Gain on the MOTU was set to a reasonable recording level without intentional clipping.

I also checked the unglamorous thing: was I accidentally talking into the wrong side of the mic? No.

For most of the testing I used this SM7dB configuration:

- Bass roll-off / low-frequency cut: ON
- Presence boost: ON
- Internal preamp: ON
- 48V phantom power on the MOTU: ON

The SM7dB sounded darker than the Yeti on my voice, so the idea was to cut some low-frequency / proximity buildup and add a little upper-mid presence and intelligibility.

I did not stop at one switch setting, though. I experimented with the EQ controls on purpose, because I did not want the whole experiment to amount to "I accidentally used the wrong Shure voicing."

## How the blind tests worked

I recorded both microphones in the same office, from the same position, about 3 to 4 inches from my mouth. The Blue Yeti was in cardioid mode. The spoken material was the same kind of technical narration I actually record for work: cloud provisioning, automation workflows, Git, job templates, inventory, networking, Kubernetes, and similar topics. Each take was a separate script reading rather than a live A/B switch mid-sentence, so delivery varied a little from take to take, as it would in real work.

I recorded inbound audio with Camtasia. No special audio-enhancement processing was the point of the experiment. Camtasia was just the capture path for both microphones.

For the MOTU M2 path, macOS Audio MIDI Setup showed the interface running at 48,000 Hz with 2-channel 24-bit integer audio:

![MOTU M2 in Audio MIDI Setup at 48,000 Hz, 2 ch 24-bit Integer](/assets/images/motu-m2-audio-midi-setup.png)

Then I asked ChatGPT, running GPT-5.6 Sol, to compare the recordings.

Important caveat: I treated GPT-5.6 Sol as a subjective blind listener, not as laboratory audio-analysis equipment. It was evaluating the sound of the samples I gave it. It was not producing frequency-response charts, THD numbers, or any other official measurement of microphone quality.

What made the experiment interesting was simpler than that.

I did not tell it which microphone was which.

Instead of labeling the files "Yeti" and "Shure," I used arbitrary names:

- Mic 1 vs. Mic 2
- Mic A vs. Mic B
- Frodo vs. Bilbo
- SEALs vs. Delta Force

Only after ChatGPT picked a preference did I reveal which recording came from which microphone.

## Play along

If you want to try this yourself before reading the results, here are three of the blind pairs. Pick which sample you prefer in each round. Microphone identities are at the bottom of the post.

### Round 1: Mic 1 vs. Mic 2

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

### Round 2: Frodo vs. Bilbo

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

### Round 3: SEALs vs. Delta Force

This is the round where I also changed the SM7dB bass response. SEALs is the corrected take.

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

Write down your picks, then keep reading.

## Four valid tests. Four Yeti wins.

Across four valid blind comparisons, GPT-5.6 Sol independently selected the Blue Yeti every time.

Four tests.
Four Yeti selections.
Zero SM7dB selections.

That gets more interesting once you know what the model expected.

In an early test, ChatGPT selected one sample as sounding fuller, smoother, more controlled, and more polished. Then it guessed that the preferred recording was probably the SM7dB.

It was wrong.

When I revealed the identities, the recording it preferred was the Blue Yeti.

That was the moment the experiment stopped being a boring "new gear is better" story. The listener's expectation favored the expensive Shure. The blind preference favored the Yeti.

I kept the labels hidden for the later tests. The same general preference continued.

When GPT-5.6 Sol described the sample that later turned out to be the Yeti, it used subjective language like:

- more open
- clearer
- more natural
- better articulation
- fuller or more pleasing on my particular voice

Those are listening impressions, not lab results. The useful part is the consistency.

## Changing the SM7dB EQ did not flip the result

I did not simply test one SM7dB configuration and quit.

For the SEALs vs. Delta Force comparison in particular, I changed the bass response. I disabled the bass roll-off and returned the SM7dB's low-frequency response to flat / full. The question was straightforward: if I kept more bass and low-mid information, would my voice sound richer enough for the SM7dB to win?

This was also the comparison involving a corrected MP4 versus M4A pair.

There was an invalid SEALs vs. Delta Force attempt first. I accidentally supplied the same audio twice. ChatGPT correctly detected that the two recordings were identical, so that comparison was discarded. It does not count.

After I supplied the correct SEALs recording and ran the blind comparison again, GPT-5.6 Sol still preferred the Blue Yeti.

Other switch-setting experiments happened during the testing as well, including the Frodo / Bilbo comparison. I am not going to invent exact switch configurations for every individual test. The important point is that I experimented with the SM7dB's frequency-response controls, including specifically restoring the full bass response for SEALs vs. Delta Force, and the overall blind preference did not change.

I also sent the Frodo / Bilbo pair to a co-worker over Slack without telling him which was which. He did not need a long analysis:

![Slack message preferring Frodo over Bilbo, with the reveal that Frodo was the Yeti](/assets/images/mic-test-slack-frodo-bilbo.png)

## Why the Yeti may suit my voice better

This does not establish that the Blue Yeti is technically superior to the Shure SM7dB.

The SM7dB has real advantages:

- strong rejection of unwanted room / background sound
- predictable close-mic behavior
- professional XLR connectivity
- rugged construction
- built-in active preamp
- suitability for broadcast and untreated or noisy environments

The MOTU M2 also did not look like an obvious weak link. I did not hear obvious clipping, distortion, or excessive preamp noise that explained the result.

The simpler explanation may just be tonal match.

The Yeti is a condenser. The SM7dB is a dynamic broadcast microphone with a darker, more controlled presentation. On my voice, in my office, without substantial post-processing, the Yeti's character may simply be more complementary. Openness and articulation matter a lot for the kind of technical narration I record. A darker, tighter broadcast sound may be excellent for many people and still not be the best match for me.

## What this does and does not prove

This was not a scientific microphone shootout.

There was one speaker: me.
There was one real-world recording environment: my office.
The listener was GPT-5.6 Sol evaluating recordings subjectively.
I also experimented with microphone settings rather than locking one laboratory-controlled SM7dB configuration across every comparison.

So the conclusion is not:

"The Blue Yeti is better than the Shure SM7dB."

The useful conclusion is narrower:

In my actual recording environment, with my voice, I repeatedly preferred the result from the microphone I already owned, and a blind listener independently made the same choice four times.

That is a much more useful conclusion for a purchasing decision than any internet ranking of "best microphones for creators."

## What I might try next

I am considering returning the SM7dB.

Before giving up on XLR entirely, though, I may keep the MOTU M2 temporarily and test a good XLR large-diaphragm condenser. That would be a more revealing experiment, because the Yeti itself is a condenser.

The comparison would then be:

- Blue Yeti condenser + built-in USB interface
- versus an XLR condenser + MOTU M2

That could help determine whether I simply prefer the condenser microphone characteristic on my voice, rather than concluding that XLR itself provides no benefit.

A microphone such as the RØDE NT1 is one possible candidate.

If an XLR condenser consistently beats the Yeti in another set of blind tests, then the SM7dB may simply have been the wrong microphone for my voice.

If the Yeti wins again, I will probably return the MOTU as well and accept the much cheaper conclusion: the microphone I already owned works extremely well for me.

## What I'd recommend before spending hundreds

If you are thinking about upgrading your microphone because you saw someone with a big broadcast mic on YouTube, here is the short version of what I learned:

1. Test in the environment where you actually record.
2. Record the kind of material you actually publish.
3. Hide the brand names from whoever is listening, including yourself if you can.
4. Expectation bias is real. Expensive gear sounds more expensive when you know it is expensive.
5. Diminishing returns show up fast once you already have a competent microphone.
6. Technical reputation and subjective preference are not the same thing.

Or shorter:

Don't buy the microphone that is supposed to sound better.

Buy the microphone that actually sounds better on you.

## Spoiler: which mic was which

If you want to keep any remaining mystery intact, stop here.

For the named comparisons above:

- Mic 1 was the Shure SM7dB
- Mic 2 was the Blue Yeti
- Bilbo was the Shure SM7dB
- Frodo was the Blue Yeti
- SEALs was the Blue Yeti
- Delta Force was the Shure SM7dB

That means the recording GPT-5.6 Sol preferred in those rounds was the cheaper USB condenser I already owned.
