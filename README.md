# Pricing a Prenup with Black–Scholes

**Satirical paper with real math: a prenup priced as a financial put option, worth the most at the seven-year itch.**

📄 **[Read the paper (PDF)](prenup-put.pdf)** · by Jimmy Edgar (@jimmyedgar)

## What is this?

A prenup is insurance against a marriage losing value, and in finance that insurance is called a put option. This paper prices it with Black–Scholes. Either spouse can be the wealthier one.

It is written like a real academic paper, with definitions, theorems, proofs, graphs and real citations. The subject is a joke; the math is not.

## The findings

- A fair prenup costs **12.5%** of the protected wealth, about **$124,600 per million**.
- A prenup is worth the most at **7.2 years**, the seven-year itch.
- Marrying without one means you have **sold insurance on your own marriage**.
- Marriage + prenup = the vibes + a savings bond (put–call parity).

> someone priced a prenup with Black–Scholes and proved it's worth the most at the seven-year itch 😭😭😭😭😭

## Abstract

*Full title: The Prenup Is a Put Option: Black–Scholes Pricing of Prenuptial Agreements, Put–Call Parity for Marriage, and a Proof That a Prenup Is Worth the Most at the Seven-Year Itch*

We price a prenuptial agreement with Black–Scholes. A prenup that guarantees the wealthier spouse a floor on what they leave with is a European put on their stake in the marriage, and put–call parity then gives an exact identity: a marriage plus a prenup is a bond plus a call option on the vibes. Equivalently, marrying without a prenup is holding the same bond and call while short the prenup: you have written insurance on your own marriage. The same contract is a protective put for one spouse and a covered call for the other. Under an illustrative calibration the fair price of an at-the-money prenup is 12.5% of the protected stake, or about \$125{,}000 per million. Because the put is worthless both at the wedding and at infinity, its value peaks in between, at $T^\star\approx7.2$ years. A marriage that lasts forever makes the prenup worth exactly zero, so anyone who values it at more than zero, whether by asking for one or by refusing to sign one, has privately assumed that it will not.

## Build it yourself

The paper is a single LaTeX file. Compile it with [Tectonic](https://tectonic-typesetting.github.io):

```bash
tectonic prenup-put.tex
```

## More papers in the series

- [Why 6′0″ Is the New 5′10″](https://github.com/majentacolor-maker/6ft-is-the-new-5ft10)
- [You Can’t Multiply Her Body Count by Three](https://github.com/majentacolor-maker/body-count-math)
- [Every Situationship Is a Ponzi Scheme](https://github.com/majentacolor-maker/situationship-ponzi-scheme)
- [It’s Mathematically Impossible for Everyone to Marry Up](https://github.com/majentacolor-maker/nobody-can-marry-up)
- [The 37% Dating Rule Becomes the 1% Rule](https://github.com/majentacolor-maker/the-37-percent-dating-rule-is-broken)
- [The Talking Stage Obeys the Laws of Thermodynamics](https://github.com/majentacolor-maker/thermodynamics-of-the-talking-stage)
- [A Situationship Is a Stock Option: Never Commit Early](https://github.com/majentacolor-maker/situationship-is-a-stock-option)
- [Saying “I’m a Nice Guy” Makes You Less Likely to Be One](https://github.com/majentacolor-maker/saying-im-a-nice-guy)
- [Your Ex’s 1 A.M. “Hey” Is a Poisson Process](https://github.com/majentacolor-maker/your-ex-texts-hey-at-1am)
- [There Is No Good Time to Ask “What Are We”](https://github.com/majentacolor-maker/no-good-time-to-ask-what-are-we)
- [Ghosted, Married or Traded Up: The Odds After You Text Back](https://github.com/majentacolor-maker/ghosted-or-married)
- [“wyd” Contains Less Than One Bit of Information](https://github.com/majentacolor-maker/wyd-is-less-than-one-bit)
- [“I’m Fine” Is a Mathematically Perfect Cipher](https://github.com/majentacolor-maker/im-fine-is-a-perfect-cipher)
- [Your Group Chat Needs 3f+1 Friends to Decide If He’s a Red Flag](https://github.com/majentacolor-maker/group-chat-red-flag-consensus)
- [What Your Instagram Story View Time Reveals](https://github.com/majentacolor-maker/instagram-story-view-timing)
- [The Optimal Number of Times to Check Your Ex’s Profile Is One](https://github.com/majentacolor-maker/how-often-to-check-your-ex)
- [At Most One Girl Can Be “Not Like Other Girls”](https://github.com/majentacolor-maker/not-like-other-girls)
- [Infinitely Many Gym Selfies Are Worth Exactly Two](https://github.com/majentacolor-maker/gym-mirror-selfie-economics)
- [Your Dating Bio Fits in Two Bytes](https://github.com/majentacolor-maker/dating-bios-fit-in-two-bytes)
- [Astrology Compatibility Only Checks One Bit](https://github.com/majentacolor-maker/astrology-compatibility-is-one-bit)
