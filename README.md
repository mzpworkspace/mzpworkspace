<picture>
  <source media="(max-width: 640px)" srcset="./assets/banner-narrow.svg">
  <img src="./assets/banner.svg" width="100%" alt="Mahammadali Palsaniya. Security engineer, founder of Ideolect. I find where someone could get in, and prove it.">
</picture>

I build security software that walks into a company the way a stranger would, on a copy, and shows the people who run
it how far that stranger would get.

**[Pencore](https://github.com/Ideolect/Pencore)** · **[Ideolect](https://github.com/Ideolect)** · **[storive.in](https://www.storive.in)** · **[Email](mailto:mhdali@storive.in)** · **[X](https://x.com/mhdali_140)** · **[LinkedIn](https://www.linkedin.com/in/mhdali-palsaniya-68233923b)**

## What I build

### [Pencore](https://github.com/Ideolect/Pencore)

One cyber security platform for everything a company runs: code, cloud, servers, networks, containers, databases and
identities. It finds the bugs, attacks them in an isolated sandbox, and explains each one in an attacker's words.
Nothing of the company's is ever changed. It is one static Go binary, and anyone can read the source.

Around it: [packs](https://github.com/Ideolect/Pencore-packs) ·
[bench](https://github.com/Ideolect/Pencore-bench) ·
[siem](https://github.com/Ideolect/Pencore-siem) ·
[guard](https://github.com/Ideolect/Pencore-guard) ·
[sigma-cli](https://github.com/Ideolect/Pencore-sigma-cli)

### [IronPillar & Argon](https://github.com/mzpworkspace/Pensuite-Infra)

A bug bounty engine. IronPillar, in Python, watches public programs and works only on what is new. Argon, in Rust,
decides what counts as a finding, so the same evidence always gives the same answer. Hostile files are opened inside
Firecracker microVMs.

### [Ideolect](https://github.com/Ideolect)

The home of all of it, and of what comes beside Pencore: HMOS, a public AI; Renva, a design app; the Ideolect Browser;
and Clotser.

## What I build it with

<picture>
  <source media="(max-width: 640px)" srcset="./assets/stack-narrow.svg">
  <img src="./assets/stack.svg" width="100%" alt="Languages: Go, Rust, C, C++, C#, Python, Java, PHP, JavaScript, TypeScript, HTML, CSS. Frameworks: Node.js, React, Next.js, Vue.js, Express, Three.js. Cloud: AWS, Google Cloud, Azure, Akamai, Oracle Cloud. Platform: Kubernetes, Docker, Linux, GitHub Actions.">
</picture>

Read some of it:

| Language | In the open |
|---|---|
| **Go** | [the Pencore binary](https://github.com/Ideolect/Pencore/tree/main/internal) |
| **Rust** | [the Argon verdict engine](https://github.com/mzpworkspace/Pensuite-Infra/tree/main/src) |
| **Python** | [the IronPillar hunting layer](https://github.com/mzpworkspace/Pensuite-Infra/tree/main/ironpillar) |
| **C** | [the microVM watchdog](https://github.com/mzpworkspace/Pensuite-Infra/blob/main/scripts/microvm_watchdog.c) |
| **PHP** | [the WordPress plugin reader](https://github.com/mzpworkspace/Pensuite-Infra/blob/main/scripts/wp_surface_extract.php) |
| **Java** | [the APK signature oracle](https://github.com/mzpworkspace/Pensuite-Infra/blob/main/scripts/ApksigOracle.java) |
| **TypeScript, React, Three.js** | [the storive.in studio site](https://github.com/mzpworkspace/okdesign/tree/main/src) |

## How I work

- **Solution first.** Every finding, message and page opens with the answer.
- **Proof before claims.** A bug is a bug when the attack worked and its marker came back. Until then it is a lead.
- **Never on the live system.** Attacks run on a copy. People make the changes.
- **The right language for the job.** C next to the kernel, Rust where a verdict must not move, Go where one file
  has to run anywhere, TypeScript where a person is looking.

## Work with me

If you run systems other people depend on, or want to build or back this work, write to
**[mhdali@storive.in](mailto:mhdali@storive.in)**.

<sub>Made in India, for everyone everywhere. Logos belong to their owners and only name the tools I use.</sub>
