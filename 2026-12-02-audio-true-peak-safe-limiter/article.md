---
title: Why Your Limiter Can Hold -1 dBFS but Not -1 dBTP
---

I set a limiter to -1.0 dBTP on a 48 kHz master last month. The sample peak came back at -1.0, exactly as asked, and the track still measured -0.4 dBTP on an oversampled meter. Nothing is broken. The limiter did its job on the only thing it can see — samples — yet the waveform between them kept a peak the samples never touched.

## The Meter Reads a Waveform, Not a File

A sample peak is the largest number stored in the file. A true peak is the largest value of the continuous waveform that those numbers reconstruct. They are not the same quantity, and the gap between them forces each mastering decision that follows.

ITU-R BS.1770 handles the gap by oversampling. The meter rebuilds the waveform at four times the sample rate and takes the maximum of the denser grid, which is why true peak is reported in dBTP and sample peak in dBFS.

The size of the gap depends on how the sample grid lands on the crests. I generated unit-amplitude sines at 48 kHz and searched the phase offset that hides the most peak from the grid, then converted each worst case to decibels:

<ul>
<li>1 kHz: 0.02 dB hidden</li>
<li>6 kHz: 0.69 dB hidden</li>
<li>12 kHz: 3.01 dB hidden</li>
<li>16 kHz: 1.25 dB hidden</li>
<li>20 kHz: 0.30 dB hidden</li>
</ul>

The result is not monotonic, and that surprised me. 12 kHz at four samples per cycle with crests landing at 45 degrees hides a full 3 dB, the theoretical worst case for a sine. 20 kHz hides only 0.30 dB because the phase lattice there sits dense enough that a sample always falls close to a crest.

Real program material falls between those cases. For example, a bright cymbal crash near 12 kHz sits close to the worst row in that list, and measured content of that kind carries 0.5 to 1.5 dB of peak above its loudest sample.

## A Limiter Only Clamps What It Can Sample

FFmpeg's `alimiter` works on samples. Its "limit" is a sample threshold, and the name invites the mistake. Hand it a value of -1.0 dBFS and each stored sample stops at -1.0, while the reconstructed waveform between them keeps climbing. The overs show up after the limiter, in the meter, and in the encoder downstream.

The fix is arithmetic: set the limiter threshold below the ceiling, far enough below to cover the peaks the limiter cannot see. That gap is the inter-sample margin, and 1.0 dB is the default for a reason.

For a -1.0 dBTP ceiling with a 1.0 dB margin, the threshold lands at -2.00 dBFS. In linear terms that is 0.794328, the number that reaches the filter as its limit.

## The Loop Is the Product, Not the Limiter

A fixed margin is a guess about content you have not measured yet. The [True Peak Safe Limiter](https://elysiatools.com/en/tools/audio-true-peak-safe-limiter) treats it as a starting point and verifies the outcome instead of trusting the limiter's own claim.

The sequence runs four steps: measure the input true peak with the oversampled meter, apply the lookahead limiter below the ceiling, write the result as lossless PCM, and re-measure the output with that same meter. If the output still exceeds the ceiling, the margin grows by 0.5 dB and the pass repeats.

Acceptance is strict. The loop stops only when the re-measured true peak sits at or below the ceiling plus 0.05 dB of slack for meter resolution, and it allows four attempts at most.

## One Worked Case: +0.9 dBTP In, -2.0 dBTP Out

The published example is a hot 48 kHz master measuring +0.9 dBTP. Streaming ceiling, default margin, 5 ms attack, 50 ms release.

Verdict: "limited". Iterations: 1. The threshold sat at -2.00 dBFS, the output re-measured -2.0 dBTP, and the gain reduction came to 2.9 dB. Headroom under the ceiling was 1.0 dB, and integrated loudness moved by a fraction of a decibel.

Read that output twice. The limiter was asked for -1.0 dBTP and delivered -2.0 dBTP, a full decibel under target. That is the margin doing its job, not an error: the tool reserves the inter-sample space and then measures whether the reservation was enough.

## The Second Case Does Nothing, and That Is Correct

A quieter cut of the same master measures -3.1 dBTP. With the -1.0 dBTP ceiling already satisfied, the limiter never engages.

Verdict: "already-compliant". Iterations: 0. Output: 24-bit FLAC, repackaged losslessly with no gain change at all.

That branch matters for a practical reason. A tool that forces gain reduction on each upload will flatten a master that did not need it, and you cut transient detail for a number that was already legal. Refusing the work is the correct behavior.

## Where the Loop Runs Out of Room

Four attempts at 0.5 dB per step means the margin can travel 1.5 dB beyond wherever you started it. If a master is hot enough that two more decibels of margin do not fix it, the loop stops anyway.

When that happens, the file still gets written. The run reported verdict, ceiling, input and output true peaks, headroom and gain reduction, so the miss is visible in `outputTruePeakDb` against `ceilingDbTp` — but the tool does not raise an error.

Two other limits are hard. A silent file, or one too short to measure, is rejected outright, because a true peak that cannot be read is not a true peak of zero. And, according to AES TD1008, the measurement has to happen after any sample-rate conversion: a resampler after the limiter can create new peaks that the previous pass never saw.

## Four Ceilings and the Loudness Each One Costs

The four presets follow current release practice, not preference; a stereo master bound for a streaming service, for instance, ships at -1.0 dBTP. -0.3 dBTP suits lossless and hi-res releases. -1.0 dBTP is the streaming and EBU R128 broadcast default. -1.5 dBTP is the conservative streaming choice. -2.0 dBTP covers heavy lossy encoding downstream, including Amazon Music, Netflix and low-bitrate HE-AAC.

Lower ceilings cost loudness, because the limiter has to work harder for the same program. The tool reports integrated loudness before and after plus the shift in LU, so the price stays visible instead of hidden in a download.

## Two Knobs That Change the Sound, Not the Ceiling

Attack defaults to 5 ms and release to 50 ms, with valid ranges of 0.1 to 80 ms and 1 to 8,000 ms. A short attack clamps transients hard and dulls percussive material such as drum hits and piano attacks. A long release pumps the level between hits.

Two fixed settings in the filter string carry more weight than either knob. `level=false` disables auto-level, which would renormalize the output upward and defeat the ceiling. `latency=true` compensates the lookahead delay so the file does not shift against picture or against another stem.

The whole method is short enough to run by hand: set the threshold below the ceiling, measure with an oversampled meter, and repeat until the reading agrees. The limiter automates that loop, and the [full tool index](https://elysiatools.com/en/tools) covers the rest of the audio utilities.

Next time a master comes back at -0.4 dBTP under a -1.0 ceiling, the question is not whether your limiter failed. It is whether you asked it to measure the space between samples. Set the threshold below the ceiling, verify with the meter, and let the file prove the number in place of the limiter's claim.
