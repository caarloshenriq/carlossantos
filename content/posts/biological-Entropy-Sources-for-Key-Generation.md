+++
title = "Unique Is Not Secret: Biological Entropy Sources for Key Generation"
date = 2026-12-30
draft = false
tags = ["bitcoin", "cryptography", "entropy", "randomness", "trng", "security", "rust"]
description = "Can human blood seed a Bitcoin wallet? A look at biological entropy sources — from laser speckle in whole blood to synthetic DNA — how to measure them properly, and why biometric uniqueness is not cryptographic secrecy."
math = true
images = ["/images/biological-entropy/cover.jpg"]
+++

![A drop of blood falling toward a white die, watched by an old scholar](/images/biological-entropy/cover.jpg)

## Introduction: 40 bits

At the end of July 2026, bitcoin started vanishing from [Coldcard hardware wallets](https://coldcard.com/security/). Losses passed $100 million. Coldcard is the kind of device people buy precisely so their keys never touch the internet, and in fact no device was hacked: the keys were rebuilt offline, from the seeds themselves.

The cause was a build mistake made in March 2021. A configuration flag meant to disable a software fallback was set to zero, and the check that should have honored it only tested whether the flag existed, not its value. From then on, seed generation silently used Yasmarang, a small pseudorandom generator built into MicroPython, seeded from the chip's ID and its clock, instead of the hardware random number generator sitting right there on the board. [Coinkite estimates](https://blog.coinkite.com/entropy-technical-backgrounder) about 40 bits of entropy for the Mk2 and Mk3, and about 72 for newer models, against the 128 a 12-word seed is supposed to have. Nothing crashed and the seed words looked normal, so for five years nobody noticed. Users who had added at least 50 private dice rolls when creating their seed were not at risk.

It had happened before. In 2023, wallets created with the `bx seed` command of Libbitcoin Explorer (versions 3.0.0 through 3.6.0) were drained in what became known as [Milk Sad](https://milksad.info/disclosure.html) (`CVE-2023-39910`). `bx seed` used the Mersenne Twister `mt19937`, seeded with 32 bits derived from the system clock. Whether the user asked for a 128 or 256-bit seed, the real space of possibilities had $2^{32} \approx 4.3$ billion elements. An ordinary gaming PC can search all of them in a matter of days. And in 2012, [Heninger and colleagues](https://factorable.net/) scanned the entire internet and computed the RSA private keys of about 0.5% of TLS hosts, simply because those keys had been generated with insufficient entropy.

The lesson is always the same: **the entire security of a key rests on the unpredictability of the process that generated it**. The algorithm can be flawless, the curve can be sound, the implementation can be audited. If the starting number is predictable, none of that matters.

This post starts from a deliberately strange question: **can we generate cryptographic entropy from human blood?** The short answer is yes, and there is published literature on it, which we will read with a critical eye. The long answer goes through speckle physics, extractor theory, min-entropy estimators, and a conceptual distinction that gives this post its title: **being unique is not the same as being secret**.

## Mathematical foundations

### TRNG, PRNG and the standard pipeline

A pseudorandom number generator (PRNG) is a deterministic function: given the same seed, it produces exactly the same sequence. Its security depends entirely on the seed being unpredictable. A true random number generator (TRNG) obtains bits from a nondeterministic physical process, such as thermal noise, radioactive decay, or the motion of fluids.

In practice, serious systems combine the two. A well-known example is Cloudflare's [LavaRand](https://blog.cloudflare.com/lavarand-in-production-the-nitty-gritty-technical-details): cameras film a wall of lava lamps, and the images become entropy that is mixed with other sources and feeds the cryptographic generators of their servers. We will come back to it later in this post.

NIST's `SP 800-90` series describes this pipeline in three documents:

- [`SP 800-90B`](https://doi.org/10.6028/NIST.SP.800-90B): the **entropy source**, that is, the physical noise source, the health tests, and the conditioning;
- `SP 800-90A`: the **DRBG**, the deterministic generator that expands the seed;
- `SP 800-90C`: how to **combine** the two into a complete generator.

```
physical process → digitization → health tests → conditioning → DRBG → key
                                        ↑
            entropy estimation (done once, during validation:
            it determines how many samples are needed)
```

The rest of this post is about the first half of that arrow.

### Which entropy?

Entropy measures how hard something is to guess, in bits: $n$ bits of entropy is as hard as guessing one option out of $2^n$ equally likely ones. Real sources are rarely that tidy, though, so there are several ways to measure it. Two of them matter here.

**Shannon entropy** measures the _average_ surprise. Rare outcomes are very surprising, common ones barely at all, and Shannon averages the surprise over everything the source can produce:

$$
H(X) = -\sum_x P(x) \log_2 P(x)
$$

<details>
<summary>Reading the formula</summary>

| Symbol | Meaning |
| --- | --- |
| $X$ | the source: a coin, a die, a camera sensor |
| $P(x)$ | the chance of outcome $x$ |
| $-\log_2 P(x)$ | the surprise of $x$, in bits: a 1 in 2 outcome is worth 1 bit, 1 in 4 is 2 bits, 1 in 256 is 8 bits |
| $\sum_x$ | add over every possible outcome, weighting each surprise by how often it happens |

A fair coin gives $\tfrac{1}{2} \cdot 1 + \tfrac{1}{2} \cdot 1 = 1$ bit. A coin that lands heads 90% of the time gives $0.9 \cdot 0.15 + 0.1 \cdot 3.32 \approx 0.47$ bits.

</details>

**Min-entropy** ignores the average and looks only at the attacker's best single guess: always betting on the most likely outcome.

$$
H_\infty(X) = -\log_2 \max_x P(x)
$$

<details>
<summary>Reading the formula</summary>

| Symbol | Meaning |
| --- | --- |
| $\max_x P(x)$ | the chance of the most likely outcome, which is the attacker's best guess |
| $-\log_2$ | turns that chance into bits, as above |

The same 90/10 coin: the best guess is "heads", right 90% of the time, so $-\log_2 0.9 \approx 0.15$ bits per flip. Shannon said 0.47.

Going the other way, bits back into a chance: $P_{\text{guess}}(X) = \max_x P(x) = 2^{-H_\infty(X)}$. For 0.15 bits, $2^{-0.15} \approx 0.9$, the 90% we started with.

</details>

In cryptography, min-entropy is the one that counts. The attacker doesn't play the average: they start with the most likely guess. Shannon entropy measures the _average_ uncertainty; min-entropy measures the _worst case_, which is the case the attacker will exploit.

<details>
<summary>For the curious: Rényi entropies</summary>

Shannon and min-entropy are the two ends of a family called **Rényi entropies**. A parameter $\alpha$ works like a pessimism dial:

$$
H_\alpha(X) = \frac{1}{1-\alpha} \log_2 \sum_x P(x)^\alpha
$$

At $\alpha = 1$ you get Shannon (the average), at $\alpha = 2$ the collision entropy (the chance that two draws match), and as $\alpha \to \infty$ you get min-entropy (the worst case). The more pessimistic the measure, the smaller the number: $H_\infty(X) \leq H_2(X) \leq H(X)$, with equality only when every outcome is equally likely. For the 90/10 coin: 0.15, 0.29 and 0.47 bits.

</details>

**An example of how Shannon misleads.** Consider a 256-bit source that, with probability $1/2$, always returns zero and, with probability $1/2$, returns a value drawn uniformly from all $2^{256}$ possibilities (for simplicity, we ignore the overlap at zero). Its Shannon entropy is approximately:

$$
H(X) \approx \tfrac{1}{2} \cdot 1 + \tfrac{1}{2} \cdot 256 = 128.5 \text{ bits}
$$

That looks excellent. But $\max_x P(x) \approx 1/2$, so:

$$
H_\infty(X) \approx 1 \text{ bit}
$$

An attacker who simply guesses "zero" wins half the time: a source with 128 bits of Shannon entropy and 1 bit of actual security.

### How much is enough for Bitcoin?

A private key on secp256k1 is a 256-bit scalar, but the curve provides only about 128 bits of security: Pollard's rho algorithm solves the discrete logarithm in roughly $\sqrt{n} \approx 2^{128}$ operations. It works like the birthday paradox: in a room of just 23 people, two probably share a birthday, because collisions show up after about the square root of the number of possibilities. That is why 12-word `BIP39` mnemonics carry 128 bits of entropy and 24-word ones carry 256.

For comparison:

| Source                              | Min-entropy                            |
| ----------------------------------- | -------------------------------------- |
| `bx seed` (Milk Sad)                | 32 bits                                |
| 256 flips of a 90/10 biased coin    | $256 \cdot 0.152 \approx 39$ bits²     |
| Coldcard Mk2/Mk3, affected firmware | ~40 bits                               |
| Date of birth                       | ~15 bits¹                              |
| 99 rolls of a fair die              | $99 \cdot \log_2 6 \approx 255.9$ bits |
| Properly generated 24-word mnemonic | 256 bits                               |

¹ Generously assuming any day in the last 100 years is equally likely: $\log_2(100 \times 365.25) \approx 15.2$ bits. In practice it is less, since an attacker almost always knows your approximate age.

² The attacker's best guess for each flip is "heads", right 90% of the time, so each flip is worth $-\log_2 0.9 \approx 0.152$ bits.

The takeaway: add up the min-entropy of every sample your method produces. If the total falls short of 128 bits, an attacker never needs to break Bitcoin's cryptography; guessing your seed is easier.

### Extractors: from biased bits to uniform bits

Physical sources almost never produce uniform bits. The step that turns "bits with some entropy" into "nearly uniform bits" is called **extraction**.

#### The von Neumann extractor

The oldest and simplest one. Group the bits into pairs and apply:

| Pair       | Output  |
| ---------- | ------- |
| `01`       | `0`     |
| `10`       | `1`     |
| `00`, `11` | discard |

It works because `01` and `10` are always equally likely, however biased the source is. Take a coin that lands heads 90% of the time: each of those pairs shows up with probability $0.9 \times 0.1 = 0.09$. Most pairs get thrown away, so it takes about 11 flips per output bit, but every bit that comes out is fair.

The catch is that this only holds if each bit is **independent** of the previous one. A source that always alternates, `010101...`, produces only `01` pairs, and the output is `000...`, completely predictable. Von Neumann fixes **bias**, not **correlation**.

#### Hashing: concentrating, not creating

In practice, most systems skip von Neumann and run the raw bits through a hash like `SHA-256`. That is legitimate: a hash concentrates the entropy spread across many weak bits into a short, uniform output. NIST's rule of thumb ([`SP 800-90C`](https://csrc.nist.gov/csrc/media/Presentations/2023/sp-800-90c-in-depth-and-revision/images-media/session-1-mckay-sp800-90c.pdf)) is that to get $n$ bits of full entropy out, at least $n + 64$ bits of entropy must go in. For a 256-bit seed, that means 320 bits.

But a hash cannot create entropy. If 32 bits go in, at most 32 come out, even though the output looks like 256. That is Milk Sad in a nutshell: 32 bits stretched to look like 256. And the danger is that a hash always returns a full-length output: whether 256 bits of entropy went in or only 32, what comes out looks equally perfect. The only way to know what you have is to measure the input.

## Unique is not secret

The first idea that comes up when people talk about "a key from blood" is to use something **exclusive** to the person: DNA, blood type, some biomarker. It feels secure because nobody else has it. But cryptographic security does not require exclusivity; it requires **unpredictability to the attacker**. These are different properties, and biometrics have the first without the second.

![An old scholar examining fingerprints on an empty wine glass with a magnifying glass](/images/biological-entropy/wine-glass.jpg)

### Why DNA makes a terrible key

- **It is not secret.** You leave DNA on cups, strands of hair, toothbrushes. The threat model is lost from the start: the "key" is scattered all over your environment.
- **It is deterministic.** Measuring it again gives the same result. That is great for identification and terrible for a key: if a seed leaks, you generate a new one and move your funds; if your DNA leaks, you cannot get a new one.
- **It is shared.** First-degree relatives share, on average, half of the variable genetic material. Your key partially leaks through your family tree.
- **It has little real entropy.** According to the [NHGRI](https://www.genome.gov/about-genomics/fact-sheets/Participation-in-Genomic-Research), human DNA sequences are more than 99.9% identical across individuals, and that 0.1% difference is spread over the roughly 3 billion bases of the genome, which amounts to on the order of 3 million variable positions. Even those are not independent: nearby variants are inherited together (linkage disequilibrium), and the frequency of each variant in each population is known and published. The min-entropy conditioned on what an attacker knows (ancestry, relatives, public genetic databases) is far lower than "3 million positions" suggests.

### Fuzzy extractors: the formal treatment

Cryptography has a formal answer to "how do you turn biometric data into keys": the **fuzzy extractors** of [Dodis, Ostrovsky, Reyzin and Smith](https://arxiv.org/abs/cs/0602007). They solve two real problems with biometrics: readings are **noisy** (no two measurements are ever identical) and **non-uniform**.

Take two photos of your face, even on the same phone a second apart: they will never be identical pixel by pixel. Run each through a hash and you get two completely unrelated outputs, since a hash is designed to turn any tiny difference into a totally different result. A fuzzy extractor sits before the hash and corrects the reading, so that both photos map to the same value.

The construction has two parts. A **secure sketch** produces public information $s = \mathsf{SS}(w)$ that allows $w$ to be recovered exactly from any nearby $w'$, and an extractor turns $w$ into a nearly uniform key.

The catch is that this public helper data leaks part of the secret. Think of it as a correction note that anyone can read: the more errors it can fix, the more it gives away. In the classic _code-offset_ construction, the entropy left after publishing the sketch is at least:

$$
\tilde{H}_\infty(W \mid \mathsf{SS}(W)) \geq H_\infty(W) - (n - k)
$$

<details>
<summary>Reading the formula</summary>

| Symbol | Meaning |
| --- | --- |
| $W$ | the secret reading, for example a fingerprint turned into bits |
| $\mathsf{SS}(W)$ | the public sketch, the "correction note" |
| $H_\infty(W)$ | the min-entropy of the reading before anything is published |
| $\tilde{H}_\infty(W \mid \mathsf{SS}(W))$ | the min-entropy left for an attacker who has seen the sketch |
| $[n, k]$ | an error-correcting code whose codewords are $n$ bits long but carry only $k$ bits of information |
| $n - k$ | the code's redundancy, the extra bits that let it fix errors, and exactly what leaks |

A toy example: a 3-bit reading and a code with only two codewords, `000` and `111`, so $n = 3$ and $k = 1$. Before the sketch, the reading has 3 bits. After it, an attacker can narrow it down to two options: $3 - (3 - 1) = 1$ bit left.

The tilde marks an _average_ min-entropy, defined as

$$
\tilde{H}_\infty(W \mid S) = -\log_2 \mathbb{E}_{s \leftarrow S}\left[ 2^{-H_\infty(W \mid S = s)} \right]
$$

In words: over every sketch that could be published, take the attacker's chance of guessing $W$ in one try, average those chances, and convert back to bits. It averages the _chance_, not the bits, so a few very revealing sketches are not hidden behind many harmless ones.

</details>

In other words: the more noise you need to tolerate, the more entropy you burn. And most importantly, **all of this machinery assumes that $W$ has enough min-entropy from the attacker's point of view**. It does nothing about $W$ being on the glass you left at the bar.

## Biology as a source of randomness

The argument of the previous section is against using biology as **identity**. But biology is also full of **stochastic** processes, and there the story changes completely.

### Synthetic DNA

[Meiser and colleagues](https://doi.org/10.1038/s41467-020-19757-y) (ETH Zurich, 2020) used the very molecule we just dismissed, in a different way. Instead of reading someone's DNA, they **synthesized** it: strands built letter by letter, with the chemistry picking A, C, G or T at random at each position. They then sequenced the result and turned it into bits.

The source is not perfect: G and T show up more often than A and C, and the bias drifts along the strand. So the bits go through the von Neumann extractor, and the output is validated with NIST's statistical tests.

It is the perfect illustration of this post's title: **the same DNA that is useless as identity is useful as a process**. In a person's genome, the uncertainty is about _who_ they are, and that is public. In random synthesis, the uncertainty is about _what the chemistry did_, and nobody knows that.

### Blood in flow: speckle

[Yoon and colleagues](https://doi.org/10.1038/s41598-024-58088-6) (Scientific Reports, 2024) went straight to the point: they used **whole blood**. One detail the title leaves out: the blood comes **from rats**, drawn from the tail vein of Sprague Dawley rats. The blood flows through a 45 µm high microfluidic channel, a 532 nm green laser crosses the flow and forms a **speckle** pattern, which is filmed by an sCMOS camera at 1,250 frames per second.

Speckle is the grainy pattern you see when you point a laser pointer at a wall. Laser light is coherent: its waves march in step. When it passes through something rough, like a suspension of cells, each bit of light takes a slightly different path, and at every point of the camera they add up. In step, they make a bright spot; out of step, they cancel into a dark one. The result is a pattern of bright and dark grains that depends on the exact position of every cell.

When there are many cells and their effects are fully random, the brightness of a pixel follows an exponential distribution: dark pixels are common, bright ones are rare. That makes a single pixel surprisingly hard to guess. With a mean brightness of 50 gray levels, its min-entropy is:

$$
H_\infty = -\log_2\left(1 - e^{-1/50}\right) \approx 5.66 \text{ bits per pixel}
$$

<details>
<summary>Reading the formula</summary>

Since dark pixels are the most common, the attacker's best guess is always "the darkest level". The term $1 - e^{-1/50}$ is the chance that a pixel with a mean brightness of 50 falls in that darkest level: about 2%. Applying min-entropy, $-\log_2 0.0198 \approx 5.66$ bits. That is roughly like guessing one value out of 50 equally likely ones, which makes sense: the pixel spreads over about 50 levels.

</details>

That number is misleading, for two reasons.

**Neighboring pixels are alike.** Each speckle grain covers several pixels, and pixels in the same grain carry the same information. If a grain covers 4 × 4 pixels, a million pixels hold only about 62,500 independent values.

**Consecutive frames are alike.** The pattern only changes when the cells move. The time it takes to turn into a new pattern is the **decorrelation time**, $\tau_c$. If the camera shoots much faster than $\tau_c$, the next frame is almost a copy of the previous one, and counting 5.66 bits for each frame counts the same thing over and over. The sampling rate must be compared with $\tau_c$, not chosen by how fast the camera is. We will come back to this point, because it is central to evaluating Yoon's work.

## Where does the entropy come from, anyway?

Every camera-based source has at least two overlapping sources of randomness: **the scene** and **the sensor**.

### The sensor alone is already a TRNG

A CMOS sensor with the lens capped does not produce a perfectly black image. There is:

- **Dark current**: electrons generated thermally in the silicon, a Poisson process. The number of electrons $N$ in a pixel during an exposure follows $N \sim \text{Poisson}(\lambda)$, with $\text{Var}(N) = \lambda$;
- **Shot noise**: the same Poisson statistics applied to photons when there is light;
- **Read noise**: approximately Gaussian, with standard deviation $\sigma_r$;
- **Quantization** by the analog-to-digital converter.

The more electrons a pixel collects on average, the more the count fluctuates, and the harder it is to guess. For a Poisson distribution with large mean $\lambda$, the most likely count has probability of about $1/\sqrt{2\pi\lambda}$, so:

$$
H_\infty \approx \tfrac{1}{2}\log_2(2\pi\lambda)
$$

<details>
<summary>Reading the formula</summary>

| Symbol | Meaning |
| --- | --- |
| $\lambda$ | the average number of electrons a pixel collects in one exposure |
| $1/\sqrt{2\pi\lambda}$ | the chance of the single most likely count, the attacker's best guess |
| $\tfrac{1}{2}\log_2(2\pi\lambda)$ | that chance turned into bits, the same min-entropy formula as before |

With $\lambda = 100$, the most likely count shows up only about 4% of the time ($1/\sqrt{2\pi \cdot 100} \approx 1/25$), which is about 4.65 bits.

</details>

This assumes **single-electron resolution**, though. The converter gain (several electrons per digital level) reduces it in practice.

[Park and colleagues](https://doi.org/10.1109/ACCESS.2019.2926825) (IEEE Access, 2019) built a TRNG using only the dark noise of a CMOS sensor, with no light source or optics. Hughes and Gupta (UCSC) showed how to scale this kind of generator to gigabit rates. And Cloudflare's wall of lava lamps, LavaRand, films a chaotic scene with a camera and uses it as an **additional** entropy source for its production servers. Today it [shares the job](https://blog.cloudflare.com/harnessing-office-chaos/) with wave machines in Lisbon, suspended rainbows in Austin, and double pendulums in London.

### Scene versus sensor

This leads to the question the rest of this post tries to answer quantitatively:

> When we photograph blood, how much of the entropy comes from the blood and how much from the camera?

For a **static photo of a blood smear**, the intuition is that most of the least significant bits come from the sensor. The position of the red blood cells is random, but it is fixed once the slide dries: take two photos and the scene will be the same; only the noise changes.

For **dynamic speckle in flow**, the situation is reversed. The scene changes every $\tau_c$, and the intensity variation caused by speckle is much larger than the sensor noise. The entropy comes from the sample, **as long as** the sampling respects the decorrelation time.

The experiment later in this post tries to measure that separation.

## What the papers show (and what they don't)

The two papers I found tackle the problem from different angles.

Meiser and colleagues (2020) build DNA with letters picked at random by the chemistry, read the result, and turn it into bits. Yoon and colleagues (2024) shine a laser through rat blood flowing in a microscopic channel and film the speckle pattern that forms. In both cases, the bits come out biased, go through the von Neumann extractor, and in the end pass NIST's statistical tests.

That is where the problem lies: passing the tests does not prove there is entropy. The sequence `SHA256(0)`, `SHA256(1)`, `SHA256(2)`... passes all of them, and anyone who knows the recipe can reproduce it. Coldcard spent five years generating seeds that looked perfect and had as little as 40 bits.

And neither paper measures how much entropy the source has before processing. Yoon's case has one more curious detail: by the authors' own numbers, the pattern takes about 3 seconds to change, and each experiment films less than 1 second. That is a thousand photos, but of the same cloud.

I am not saying these sources are bad. Flowing blood and synthetic DNA may well be great sources of entropy. I am saying that, with what has been published, there is no way to tell.

## Experiment: public blood, simulated speckle

I don't have a lab, so the experiment is a simulation. But it starts from real data: images of actual blood smear slides. On top of them I simulate the laser, the motion of the cells, and the camera. The advantage is being able to switch each piece on and off and see where the entropy actually comes from.

1. **Real cells.** I use [BCCD](https://github.com/Shenggan/BCCD_Dataset), a public dataset with 364 images of blood smear slides. From its annotations I take the position and size of each red blood cell, so the cell geometry is not made up.

2. **Laser.** Each red blood cell delays the light passing through it a little, more at the rim (which is thicker) and less at the center. A single layer of cells delays the light too little to form "real" speckle, so I stack 10 layers to mimic a volume of blood, as in Yoon's channel. The final pattern comes out of a Fourier transform:

   $$
   I = \left|\mathcal{F}\left\{A \cdot e^{i\phi}\right\}\right|^2
   $$

   <details>
   <summary>Reading the formula</summary>

   | Symbol | Meaning |
   | --- | --- |
   | $\phi$ | how much each point of the light is delayed by the cells in front of it |
   | $e^{i\phi}$ | the light wave, shifted by that delay |
   | $A$ | the aperture: 1 where light passes, 0 where it is blocked |
   | $\mathcal{F}$ | the Fourier transform, which gives what the light looks like far away, at the camera |
   | $\lvert \cdot \rvert^2$ | turns the light wave into the brightness the camera records |

   </details>

3. **Motion.** In every frame, the cells move a little, and I control how much. One important detail: the aperture the light passes through stays still. If all the blood moved together, the pattern would not change; it changes because different cells enter and leave the beam. This lets me measure the decorrelation time of each configuration instead of assuming it.

4. **Camera.** On top of the ideal image, I apply the noise of a real sensor: photon noise, thermal noise, and read noise, and at the end I round everything to 8 bits.

5. **Measurement.** I turn pixels into bits in three ways: the full pixel value, 1 bit per pixel as Yoon does, and that last one after von Neumann. Each sequence gets two estimates: the naive one, which only looks at the most common value, and the one from [NIST's official tool](https://github.com/usnistgov/SP800-90B_EntropyAssessment), which runs every `SP 800-90B` estimator and keeps the lowest.

The heart of the simulation, the laser step, fits in a few lines of Rust:

```rust
use rustfft::{num_complex::Complex, FftPlanner};

/// Far-field speckle intensity: I = |FFT2(A · e^{iφ})|²
fn speckle(phase: &[f64], aperture: &[f64], n: usize) -> Vec<f64> {
    let mut field: Vec<Complex<f64>> = phase
        .iter()
        .zip(aperture)
        .map(|(&phi, &a)| Complex::from_polar(a, phi))
        .collect();

    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(n);

    // Separable 2D FFT: rows first, then columns
    for row in field.chunks_mut(n) {
        fft.process(row);
    }
    let mut col = vec![Complex::new(0.0, 0.0); n];
    for c in 0..n {
        for r in 0..n {
            col[r] = field[r * n + c];
        }
        fft.process(&mut col);
        for r in 0..n {
            field[r * n + c] = col[r];
        }
    }

    field.iter().map(|z| z.norm_sqr()).collect()
}
```

A sanity check: with fully random phases, the contrast of the pattern this code produces is 1.009, against the theoretical value of 1 for fully developed speckle.

The full code and every parameter are in the [blood-entropy](https://github.com/caarloshenriq/blood-entropy) repository.

### Configurations

| #     | Configuration                                                       | Question                                                       |
| ----- | ------------------------------------------------------------------- | -------------------------------------------------------------- |
| A     | Sensor alone, lens capped (low and high gain)                       | What is the camera's baseline?                                 |
| B     | One real smear photographed over and over                           | Does the static scene add anything beyond the sensor?          |
| C     | A single speckle frame, noiseless detector                          | How much entropy comes from the cell geometry alone?           |
| D     | Dynamic speckle + sensor, cells move a lot ($\Delta t \gg \tau_c$)  | A "well-behaved" source                                        |
| E     | Dynamic speckle + sensor, cells barely move ($\Delta t \ll \tau_c$) | How much does sampling too fast inflate the naive estimate?    |
| Sweep | Dynamic speckle, cells moving from 0.02 to 8 pixels per frame       | How does entropy change as the cells move more between frames? |
| F     | Dataset images as they are (JPEG)                                   | What does compression do to the least significant bits?        |

### Results

For each configuration, I compared two estimates of entropy per 8-bit sample: the naive one, which only looks at the most common value, and the one from NIST's official tool.

| Configuration                | Naive | NIST |
| ---------------------------- | ----- | ---- |
| A: sensor only, high gain    | 4.70  | 3.09 |
| A: sensor only, low gain     | 0.14  | 0.13 |
| B: static photo of the smear | 4.27  | 1.49 |
| C: static speckle, no noise  | 4.96  | 1.01 |
| D: fast-changing speckle     | 5.44  | 3.49 |
| E: slow-changing speckle     | 4.92  | 0.01 |
| F: dataset JPEGs             | 5.55  | 0.33 |

What struck me most is the left column: apart from the low-gain sensor, the naive estimate always lands between 4 and 5.5 bits. It doesn't matter whether the source is good (D) or practically dead (E): looking only at the most common value, both look the same.

![Estimated entropy vs. how much the cells move between frames](/images/biological-entropy/entropy_vs_movement.png)

The sweep shows why. I gradually increased how much the cells move between one frame and the next. When the pattern takes hundreds of frames to change, the real entropy stays close to zero: they are different photos of the same pattern. As each photo starts showing a new pattern, it rises and levels off near 3 bits. The naive estimate sits near 5 bits from start to finish. A faster camera doesn't produce more entropy; it just takes more photos of the same thing.

#### Translating into seeds

Bits per sample are abstract, so it's worth converting them into what matters: a 256-bit seed. Under NIST's rule, that requires 320 bits of entropy going into the conditioning function. The table shows how many samples the naive estimate would say are enough, how much real entropy those samples carry, and how many would actually be needed.

| Configuration     | Naive says enough | Real entropy in those samples | Samples actually needed |
| ----------------- | ----------------- | ----------------------------- | ----------------------- |
| D: fast speckle   | 59                | 206 bits                      | 92                      |
| B: static photo   | 75                | 112 bits                      | 215                     |
| C: static speckle | 65                | 65 bits                       | 319                     |
| F: JPEG           | 58                | 19 bits                       | 961                     |
| E: slow speckle   | 66                | 0.7 bits                      | 31,531                  |

For almost every source, the naive estimate says the same thing: 60 to 75 samples are enough. The real requirement ranges from 92 to over 31,000. Anyone who trusted the naive estimate with source E would end up with a "256-bit seed" holding less than 1 bit of entropy. Worse than Milk Sad, and worse than Coldcard.

#### The hash trap

Both papers evaluate the output after processing. To see what that hides, I ran each source through SHA256 in two ways: a plain hash of 32-byte blocks, and a chained hash, where each block also carries the previous hash, like a real entropy pool. Then I ran the NIST tool again.



| Configuration       | Source | Plain hash | Chained pool |
| ------------------- | ------ | ---------- | ------------ |
| A: sensor, low gain | 0.13   | 0.22       | 7.35         |
| E: slow speckle     | 0.01   | 0.02       | 7.19         |
| F: JPEG             | 0.33   | 0.56       | 7.38         |
| C: static speckle   | 1.01   | 7.19       | 7.27         |
| B: static photo     | 1.49   | 7.19       | 7.34         |
| D: fast speckle     | 3.49   | 7.12       | 6.64         |

The plain hash still leaves traces: in sources that repeat identical stretches (capped sensor, slow speckle, JPEG), the same input block produces the same hash, and NIST picks up the repetition. But the chained pool hides everything. After it, every source lands between 6.6 and 7.4 bits per byte, including one with 0.01 bits going in. No hash created that entropy: it only erased every sign that it wasn't there.

That is exactly what happened with Coldcard. A generator with internal state never repeats its output, so five years of seeds looked perfect. Testing after conditioning says nothing about the source. Only measuring the source does.

#### Other results

- **In a static photo, the blood contributes nothing.** The 1.5 bits of configuration B come from camera noise. And the Yoon-style bit, "is this pixel brighter than the average?", has practically zero entropy (0.0008).
- **The camera alone is already a source.** With the lens capped and high gain, the sensor delivers about 3 bits per sample.
- **The Yoon bit is worth at most a quarter of a bit.** Even in the best case, the "bright or dark" bit never went above 0.27 bits of real entropy.

Keep in mind that this is a simulation, so the absolute numbers depend on the parameters I chose. What it shows reliably are the trends: the naive estimate can't tell good sources from bad ones, sampling faster than the decorrelation time doesn't create entropy, and testing after the hash hides everything.

### Limitations

- **Thin screens, single scattering.** Yoon's experiment uses whole blood in a channel, with multiple, volumetric scattering. Stacking thin phase screens is a deliberate simplification.
- **Modeled, not measured, dynamics.** The absolute numbers depend on the parameters I chose. What the simulation shows are **mechanisms and trends**, not the entropy of real blood.
- **Ellipses, not segmented cells.** I used the bounding boxes from the annotations, not segmentation masks. Overlapping boxes add their phases.
- **Public images are already processed.** Compression and image processing alter exactly the bits that matter. Configuration F exists to measure that.
- **The simulation itself is deterministic.** All the randomness in the experiment comes from a ChaCha20 generator with a 64-bit seed. Strictly speaking, no generated file holds more than 64 bits of entropy: anyone who knows the seed and the code can reproduce everything. What I measured is how much entropy an estimator that **does not know the model** would attribute to each mechanism. That is exactly the gap between "looks random" and "is unpredictable" that this post is about.
- **Public images are, by definition, public.** Which brings us to the next section.

## Threat model: what if it were a real seed?

Suppose someone took this seriously and generated a wallet seed from a blood sample. The problems are not only statistical.


- **The sample is the key.** A photo of the smear, a video of the speckle, the raw bits: any of these artifacts, if leaked, reproduces the seed. Instead of a source that disappears after use, you have created a file that must be destroyed with the same care as a private key.
- **Partial reproducibility.** In the static case, the slide still exists. Anyone with access to it could try to photograph it again and, combined with some knowledge of the pipeline, narrow down the search space.
- **Opaque pipeline.** Modern cameras apply noise reduction, compression, and software "enhancements". Each step can silently destroy entropy, precisely in the bits we are using.
- **Auditability.** Nobody can tell, by looking at a seed, whether it came from a process with 256 bits or with 32. A source the user doesn't understand is a source the user can't audit.
- **Cost and risk.** Lancets, biological material, and proper disposal, to get something a six-sided die delivers with more transparency.

Compare that with 99 dice rolls: each roll contributes $\log_2 6 \approx 2.585$ bits, the process is fully auditable by the user, leaves no artifact behind, and doesn't depend on any trusted intermediate software. It is no coincidence that the Coldcard users who had rolled their own dice were the ones left untouched. Or take the standard path: the hardware TRNG combined with the operating system's generator, which is what every serious wallet already does.

## Conclusion

Can you generate entropy from blood? Yes. There is published work doing it with laser speckle in (rat) blood and with randomly synthesized DNA, although none of it measures entropy the way cryptography requires. And the road to that answer leaves three lessons that matter more than the blood itself.

**First: unique is not secret.** Biometrics, DNA, and any "exclusive" trait of a person are good for identifying, not for protecting. Security comes from unpredictability to the attacker, and min-entropy is what measures it, not Shannon entropy.

**Second: randomness comes from the process, not the object.** The same DNA is useless as identity and useful as chemical synthesis. The same blood is almost irrelevant in a static photo and can be a genuine source in flow, as long as the sampling respects the decorrelation time.

**Third: passing tests is not having entropy.** No extractor creates entropy, no hash fixes a bad source, and no statistical battery can tell 32 bits in disguise from 256 real ones. What separates a serious generator from a Milk Sad or a Coldcard is an honest estimate of the raw source.

In the end, the best entropy source for your seed is still the most boring one. But understanding why it is the best takes going through all of this.

## References

1. Coinkite. _COLDCARD Entropy: Technical Backgrounder._ 2026. https://blog.coinkite.com/entropy-technical-backgrounder
2. Coinkite. _COLDCARD Security Status_ (incident postmortem and remediation record). 2026. https://coldcard.com/security/
3. Milk Sad disclosure, `CVE-2023-39910`. https://milksad.info/disclosure.html
4. N. Heninger, Z. Durumeric, E. Wustrow, J. A. Halderman. _Mining Your Ps and Qs: Detection of Widespread Weak Keys in Network Devices._ USENIX Security 2012. https://factorable.net/
5. M. S. Turan et al. _NIST SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation._ 2018. https://doi.org/10.6028/NIST.SP.800-90B
6. NIST. _SP 800-90C: Recommendation for Random Bit Generator (RBG) Constructions._ See also K. McKay, _SP 800-90C in Depth and Revision_, RBG Workshop 2023. https://csrc.nist.gov/csrc/media/Presentations/2023/sp-800-90c-in-depth-and-revision/images-media/session-1-mckay-sp800-90c.pdf
7. NHGRI. _Participation in Genomic Research_ (fact sheet). https://www.genome.gov/about-genomics/fact-sheets/Participation-in-Genomic-Research
8. Y. Dodis, R. Ostrovsky, L. Reyzin, A. Smith. _Fuzzy Extractors: How to Generate Strong Keys from Biometrics and Other Noisy Data._ SIAM J. Computing 38(1), 2008. https://arxiv.org/abs/cs/0602007
9. L. C. Meiser et al. _DNA synthesis for true random number generation._ Nature Communications 11, 5869 (2020). https://doi.org/10.1038/s41467-020-19757-y
10. I. Yoon, J. H. Han, B. U. Park, H. J. Jeon. _Blood-inspired random bit generation using microfluidics system._ Scientific Reports 14, 7474 (2024). https://doi.org/10.1038/s41598-024-58088-6
11. B. K. Park et al. _Practical True Random Number Generator Using CMOS Image Sensor Dark Noise._ IEEE Access 7 (2019). https://doi.org/10.1109/ACCESS.2019.2926825
12. J. P. Hughes, Y. Gupta. _"The Collector": A Gigabit True Random Number Generator Using Image Sensor Noise._ UCSC.
13. J. Liebow-Feeser. _LavaRand in Production: The Nitty-Gritty Technical Details._ Cloudflare Blog, 2017. https://blog.cloudflare.com/lavarand-in-production-the-nitty-gritty-technical-details
14. Cloudflare. _Harnessing chaos in Cloudflare offices._ 2024. https://blog.cloudflare.com/harnessing-office-chaos/
15. Shenggan et al. _BCCD: Blood Cell Count and Detection._ 2018, MIT license. https://github.com/Shenggan/BCCD_Dataset
16. NIST. _SP800-90B_EntropyAssessment._ https://github.com/usnistgov/SP800-90B_EntropyAssessment
17. C. Santos. _blood-entropy._ https://github.com/caarloshenriq/blood-entropy

### Background and simulation parameters

These are not cited directly above, but underpin the physics simplified in this post and the parameters used in the [blood-entropy](https://github.com/caarloshenriq/blood-entropy) simulation.

- J. W. Goodman. _Speckle Phenomena in Optics: Theory and Applications._ 2nd ed., SPIE Press, 2020.
- G. Popescu et al. _Erythrocyte structure and dynamics quantified by Hilbert phase microscopy._ J. Biomed. Opt. 10(6), 060503 (2005). (Refractive index of red blood cells.)
- E. Evans, Y. C. Fung. _Improved measurements of the erythrocyte geometry._ Microvasc. Res. 4(4), 335–347 (1972). (Thickness profile of red blood cells.)
