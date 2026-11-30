---
layout: post
title: a simplified ai risk argument
categories: ai
usemathjax: true
toc: true
---

AI risk has hit the mainstream in the last few months, especially on the
podcast circuit (Ezra Klein had [Bill Gates on](https://podcasts.apple.com/us/podcast/bill-gatess-blunt-warning-on-a-i/id1548604447?i=1000792163003), Dwarkesh had [Paul
Christiano](https://www.youtube.com/watch?v=SyHM5hNPAEo)) and with a proposed AI-assisted proof
of the Riemann Hypothesis,[^riemann] there is less doubt that
truly novel, creative work can be done by frontier models. Nonetheless, estimates of risk vary wildly, and discussion I witness often
hits against the vagaries of "well, just how are the computers
going to kill us all?"

When even eminent insiders are making these risk pronouncements, it's hard to tell whether there's an element of
crying Wolf, but there's certainly also an element of crying Sheep, so
to speak. (Like by [Doctorow](https://news.harvard.edu/gazette/story/2026/10/digital-life-doesnt-have-to-be-this-way-cory-doctorow/) and [Zitron](https://www.wheresyoured.at/the-ai-haters-manifesto/).) For those outside of the
discursive circle, it's also strange to see probability estimates used,
and I wanted to take some time to actually make my own and show how I see
that working for people not already doing it.

## why make a likelihood estimate at all?

For those watching tech people (I mean this broadly, to say
[Silver's River culture](https://www.penguinrandomhouse.com/books/529280/on-the-edge-by-nate-silver/) people) use these estimates,
I'm sympathetic that if you're from a different discursive
culture you may say, "what is this bullshit?" But I'd really
like to invite you in. I have found that in the
process of making an estimate like this, you're forced to be
clear about your premises and how you might guess their
dependencies. This can make for actionable insights, even if
your final prediction is substantially wrong; when you find
later it is, you can generally feed that back into an improved
estimation process next time.

We can make at least two kinds of likelihood estimates, and I see people
sometimes mix these up. One kind is to assign their confidence to
a premise in and of itself, to try and say, this is how likely I think my
argument is true. This is done pretty casually and fluidly in
conversation, but can help force someone to be more precise
and thoughtful.[^dwarkesh-exchange] Then there is another type
where we try and estimate an actual outcome probability, which
requires a more grounded process of mathematical modeling.
Both are useful, so we'll go through the refinement process
together.

## ai as time machine

My own personal experience now with AI is as a programmer, or in a sense,
an _ex-programmer_, as AI agents do ~all my programming for me now. This happened quickly, in only a few years. My
primary analogy for what using AI is like is a time machine inside a computer and anything I can put
inside the computer can be fast-forwarded. Usually, with the right
starting conditions I set up, I can fast-forward code into excellent outcomes for me.
I think this analogy came to me from reading Bostrom's
[*Superintelligence*](https://www.oup.com.au/books/general-interest/art-technology/9780198739838).

Bostrom mentions three kinds of Superintelligence, which I'd summarize as
absolute **quality** gain, **speed** gain, and **volume** gain. That is, a computer
could simply do a task you can't do or do it better than you, it could do
it much faster than you, or many many computers could be ensembled into
doing the task together. My sense in talking to people is that the
absolute quality gain is fairly intuitive, while the speed and volume gains are hard to reason
about, just as it is hard to reason about what centuries of human progress
or global GDP is in some sense showing as an accumulated measure.

What is worrying people like Christiano are results like those we saw from METR, which recently looked at Anthropic's internal data and estimated that its
models' benchmark scores are now improving at nearly twice their earlier
rate—roughly two years of the previous pace of progress in one year.[^metr-acceleration] The low end of the confidence interval seems almost certain to me personally based on internal data I have in my own day job, but even the higher end is plausible to me.

<figure>
  <img src="{{ site.baseurl }}/images/metr-anthropic-aeci.png" alt="METR chart showing Anthropic model benchmark scores rising at an estimated 1.9 times their earlier rate, including internal models.">
  <figcaption>Figure 1. Anthropic model benchmark scores over time. Source: <a href="https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/">METR</a>.</figcaption>
</figure>

The concern is that we are going to see "recursive self-improvement (RSI)," which in a sense is putting the time machine in a time machine and speeding it up. This is prompting more people even in frontier labs to volunteer pausing capabilities advancement since nobody is sure defensive capability against harm is going into the same time machine, so to speak.

I personally would hold that even if no more absolute gains in capability happen, gains in volume via datacenter buildout and gains in speed via the same or continued algorithmic progress just from today's generation of models mean we have increasing momentum in capabilities in the next few years. On the physical side, one [forecast of tracked AI data center campuses](https://everydatacenter.com/buildout) projects operating IT power capacity to grow from 2026 (18.1 gigawatts) by 73% in 2027 (31.3 gigawatts) and 188% in 2028 (52.2 gigawatts).

Given I have this strong sense that capabilities momentum is gaining, how do I translate this into **risk** specifically? Well here is where I want to emphasize my analogy of "time machine for things you can put in a computer" and say explicitly, what does this capabilities increase mean as a threat vector via computer use?

## what does my likelihood estimate look like for risk?

I try to keep this very simple and have the following three claims:

1. AI capabilities are growing to fully replace human labor effort in
   **computer use**.
2. **Computer use** is a direct harm vector, even to the extent of causing
   death.
3. Consequently, the expected number of deaths from **computer use** is
   growing significantly.

First, let's do the "simpler" or "weaker" version of this game, the
epistemic confidence side, where I'm just ballparking my
personal confidence in my claims. We're now going from having
tried to be **specific** about some claims to how _truthy_ we
think they are. I'd say I'd assign 80% in C1, and 60% in C2. C1 is coming
from my own lived experience first, while C2 I have much less direct
experience of, but did experience a ransomware incident of a hospital
delaying an appointment for someone I knew (I can extrapolate pretty
easily how this could cause harm). In probability, we just multiply to
represent both things needing to be true for something to happen, so P(C1)
× P(C2 given C1) = 48%.[^probability] That gives me 48% confidence in,
roughly, "more AI computer use means more harm." How do we interpret
numbers like this? Well, if I told you I was only half-sure the milk isn't
spoiled, would you drink it? Probably not... But then, I think you'd
probably want to ask, "did you smell it?"

So let's try to actually ask and answer something stronger:
_how much **more** risk is being created for humans right now
by rising AI capabilities?_

We first want to put a number on the *base rate* of incidents
of harm involving computer use (make C2 concrete). Then we
want to estimate how much higher the base rate could be raised
by AI (make C1 concrete).

I think the first wall we hit in discussing C2 is whether we
restrict ourselves to civilian or military computer use.
I believe a lot of diverging estimates are diverging because
of data quality issues in coming up with this base estimate. One can probably assume that the best quality data on military computer use outcomes is classified, and in the lacuna left by that, nightmare scenarios aren't easy to counter. On the other hand, dismissal of risk seems to be coming from
ignoring military computer use or different weightings on risk of harm in civilian
computer use. I decided in my first attempt at this I would stay on the civilian side.

When people model things, we end up creating what we call "bounds," and
produce more "conservative" or "extreme" ("AGI-pilled") estimates. We could say here
that the military computer use is probably the "upper bound" (worst case
scenario) and in a sense the civilian use is probably the "lower bound"
(best case scenario) for risk.

## working through a risk model example

A key part of the work is to make useful simplifications and translations into things we could measure quantitatively[^model-process].

Let's start with harm estimation. I'm going to focus on deaths, to get to the worst part of our lower bound, and I am not going to mix it with anything else. That is, I don't really want to put death into the same units as broader
harms like, say, losing economically valued goods or quality of life
measures. But hopefully you can understand why economists and Effective
Altruists do that: to try and enrich their models of reality and capture more effects. I'm just
being a wuss for the sake of pedagogical simplicity.

So ok, simplification made, we'll focus on deaths due to
computer use as our measure of harm and try to predict how
many more we expect. Now we need to talk a bit about computer
use. There's two obvious limits I can think of to computer use
as a harm vector: getting _access to_ a computer that you use
to do harm, and what a given computer can _reach_ in the
world. Right now these are limited by modality somewhat: as of
the date I'm writing this, AI voice and video avatars are rare
and don't generally "pass" as human and "out in the world"
robotics is completely marginal. So for example, an air gapped
computer in a secure facility can only be reached by a human
impinged on by social engineering. Likewise, a computer can
not walk across the street and punch you but it could,
theoretically, hijack a car... Then again you should just be able to [unplug the damn thing](https://www.verysane.ai/p/ai-isnt-that-dangerous), right?

We're going to proceed in the same order as my original claims
to try and build up something we can use to produce estimates of, "given
computer use is becoming abundant, and computer use can create harm, how
much more harm do we expect to see?"


> **C1.** AI capabilities are growing to fully replace human labor effort in **computer use**.

Again, our theory of risk here is that there are a lot
of "latent" attack vectors that, but for the application of
human labor, aren't active. As AI becomes more capable of
computer use, this activation energy, so to speak, lowers, and we may begin
to see more incidents. I'm expressing that as a ratio for one specific
attack vector, which I'll call $$i$$.

$$
\textcolor{blue}{\kappa_i} = \dfrac{\textcolor{blue}{L_{human,i} + n_i\,s_i\,t_i}}{\textcolor{blue}{L_{req,i}}} \quad [\text{unitless}] \qquad (1)
$$

| Term | Meaning | Units |
|---|---|---|
| $$\textcolor{blue}{L_{human,i}}$$ | human labor available for the attack | expert-hours |
| $$\textcolor{blue}{n_i}$$ | AI copies available for the attack (volume) | count |
| $$\textcolor{blue}{s_i}$$ | useful work per copy-hour vs. a human expert (speed, adjusted for quality) | expert-hours / copy-hour |
| $$\textcolor{blue}{t_i}$$ | time available for the AI copies to work | hours |
| $$\textcolor{blue}{L_{req,i}}$$ | work the attack needs, including gaining access to the system | expert-hours |

We can represent defensive capability here too: better security can increase $$\textcolor{blue}{L_{req,i}}$$, even as AI gives attackers more labor. If we can shut the computer off, we should also be able to represent an AI convincing someone to turn it back on again...

Before AI could do any computer use, this ratio did not have the new AI terms ($$\textcolor{blue}{n_i\,s_i\,t_i}$$), and only when human labor was available at or above human labor required was the vector active. Now we could potentially make human labor zero and still be at one or above.

Of course we may want to discuss intent as well, but we're mainly going to ignore it in this model.

> **C2.** **Computer use** is a direct harm vector, even to the extent of causing death.

Computer use can't _reach_ us to cause harm in unbounded ways. Given an
incident where we can be reached (which again could be zero), it could
cause a certain death rate.

$$
\textcolor{red}{H_i} = \textcolor{brown}{P_i} \cdot \textcolor{red}{h_i} \quad [\text{deaths per incident}] \qquad (2)
$$

| Term | Meaning | Units |
|---|---|---|
| $$\textcolor{brown}{P_i}$$ | people reached by an incident for vector $$i$$ | people / incident |
| $$\textcolor{red}{h_i}$$ | expected deaths per person reached | deaths / person |

Like C1, this is attack specific which is why it is indexed with $${_i}$$.


> **C3.** Consequently, the expected number of deaths from **computer use** is growing significantly.

As $$\textcolor{blue}{\kappa_i}$$ rises, an attack may become feasible
for more actors. To isolate the effect of capability, let's hold the
number of human attempts (assume we don't have a big spike in bad actor
motivation) constant for now. While I assume human intent is not changing massively during this time period for simplicity, I do assume an AI may generate incidents through
its own sub-goals (misalignment), which is a completely new source of intent.

When we introduce things that are completely new, like the
misalignment risk, we can expect a lot of healthy debate.
There is no base rate of misalignment that goes back 20 years to help us
ground estimates (though recent experiments have measured misaligned behavior
in specific scenarios).[^misalignment-studies] Like I noted about data quality issues with military
computer use, I think the other huge reason estimates diverge is because
of how people attempt to estimate this $$\textcolor{green}{m_i}$$ term.
But no matter how ignorant we are about it, we definitely need to model it:

$$
\textcolor{green}{p_i}(\textcolor{blue}{\kappa_i}) = \textcolor{green}{a_i} \cdot \textcolor{green}{q_i}(\textcolor{blue}{\kappa_i}) + \textcolor{green}{m_i} \quad [\text{incidents per year}] \qquad (3)
$$

We can combine that incident rate with the expected harm per incident from
C2 to finally produce a risk increase term:

$$
\textcolor{red}{R_i} = \textcolor{green}{p_i}(\textcolor{blue}{\kappa_i}) \cdot \textcolor{red}{H_i} \quad [\text{deaths per year}] \qquad (4)
$$

$$
\Delta\textcolor{red}{R} = \sum_i \big(\textcolor{red}{R_{i,AI}} - \textcolor{red}{R_{i,base}}\big) \quad [\text{deaths per year}] \qquad (5)
$$

| Term | Meaning |
|---|---|
| $$\textcolor{green}{a_i}$$ | human attempts per year for vector $$i$$, held constant between scenarios |
| $$\textcolor{green}{q_i}(\textcolor{blue}{\kappa_i})$$ | chance an attempt results in an incident at that capability |
| $$\textcolor{green}{m_i}$$ | incidents per year driven by an AI's own sub-goals; zero in the no-AI baseline |
| $$\textcolor{green}{p_i}(\textcolor{blue}{\kappa_i})$$ | expected incidents per year for vector $$i$$ at that capability |
| $$\textcolor{red}{R_i}$$ | expected deaths per year for that vector |
| $$\textcolor{red}{R_{i,AI}}$$, $$\textcolor{red}{R_{i,base}}$$ | expected deaths per year with AI and at the baseline |
| $$\Delta\textcolor{red}{R}$$ | change in expected deaths per year across the vectors |


### trying out the model in practice

In the below, I had Codex actually run the model on a concrete set of
scenarios for which there is data (I won't yet say good
data): hospital ransomware attacks. What we do in applying the model is say ok, here's the base rate of harm without AI, after AI could start to have an impact, is the data consistent with seeing that rate rise? We don't know what potential rate of increase we should see.

> Treat US hospital ransomware attacks as one combined category of vectors.
> Health economists Hannah Neprash, Claire McGlave, and Sayeh Nikpay studied
> how hospital ransomware attacks affect patients. An earlier version of their
> study identified **74 attacks** from 2016 through 2021, or about **12.3 per
> year**. They estimated **42–67 excess Medicare patient deaths** over the
> same period.[^hospital-baseline]
>
> Taking the midpoint (54.5) and dividing by 74 gives an illustrative
> $$H_i$$ of **0.74 deaths per attack**. These figures come from the same
> researchers and period, but we haven't verified that the death estimate uses
> exactly those 74 attacks. The baseline death estimate is built into this
> calculation, not independently predicted.
>
> | Scenario | Attacks / year | Implied excess Medicare deaths / year |
> |---|---:|---:|
> | Historical baseline, 2016–2021 | 12.3 | 9.1 |
> | 25% more attacks | 15.4 | 11.4 |
>
> Holding harm per attack fixed, the hypothetical increase implies **2.3
> additional deaths per year**. The 25% increase is a scenario, not a measured
> AI effect. We use the observed incident rate directly because neither the
> number of attempts nor their success rate is known here; set $$m_i = 0$$.
>
> For context, the Health Management Academy separately counts hospital
> cyberattacks reported to have disrupted care: 11, 21, 13, and 12 in 2022–2025, and 8
> through September 2026.[^care-disruptions] It includes attacks other than
> ransomware and uses a different definition, so it isn't a direct test of the
> historical model. The dashed historical line shows the 2016–2021 average,
> not individual annual counts; it is not connected to the later series. Annualizing the 2026 count gives 10.7, assuming the same
> pace continues; reporting delays and seasonality could change that.
>
> <figure>
>   <img src="{{ site.baseurl }}/images/hospital-model-fit.svg?v=3" alt="The 2016–2021 hospital ransomware average, separate yearly counts of care-disrupting cyberattacks from 2022, and a hypothetical ransomware scenario.">
>   <figcaption>Figure 2. Reported hospital care disruptions and a hypothetical ransomware scenario.</figcaption>
> </figure>
>
> The UK AI Security Institute reports that models began completing expert-level
> cyber tasks in 2025.[^cyber-timeline] The disruption counts cannot isolate
> AI's effect: attempts, defenses, reporting, and harm per attack may all have
> changed.

As you can see, interestingly enough, we end up seeing no measurable effect! Now, I don't intend this model or
application of it to be rigorously predictive. Instead I hope
this showed the basic form of trying to make arguments of this
type clearer. What I'd also note is that we did a bunch of thought scaffolding to get here but even just setting that all aside and seeing that these hospital cyber attacks have not grown significantly this year makes me question what my own thinking was missing. Have defenses increased? Are we under-reporting? This got me curious about ransomware overall, for which there is some more FBI data to consider.


### trying the model with economic loss

The nice thing about this model is that we can swap out parts of the machinery and reuse them with different data. For example, given the FBI has data on monetary loss from ransomware, we can swap out our harm as defined in death units to harm as defined in monetary losses.

> Treat ransomware complaints to the FBI as one combined category. In this
> example, $$H_i$$ is reported dollars lost per complaint, and (4) gives
> reported dollars lost per year.[^fbi-ransomware]
>
> | Year | Complaints | Reported loss per complaint | Total reported loss |
> |---|---:|---:|---:|
> | 2024 | 3,156 | $3,952 | $12.47 million |
> | 2025 | 3,611 | $8,950 | $32.32 million |
>
> Complaints rose **14.4%**, while reported loss per complaint rose **126.5%**.
> Both contributed to the increase in reported losses. Holding loss per
> complaint at its 2024 average, the 2025 count would imply **$14.27 million**;
> the actual reported total was **$32.32 million**. These averages are calculated
> from the reported totals, not independently predicted.
>
> Complaints rose by 440 in 2023 and 331 in 2024. Continuing their average
> annual increase from the 2024 count gives a simple 2025 extrapolation of
> **3,542 complaints**, about 2% below the 3,611 actually reported. This uses
> only two annual increases and does not establish what would have happened
> without AI. We use complaints directly because attempts and success rates
> are not measured here, and set $$m_i = 0$$ for this exercise.
>
> <figure>
>   <img src="{{ site.baseurl }}/images/ransomware-model-fit.svg?v=3" alt="Annual FBI ransomware complaints and average reported loss per complaint from 2018 through 2025, with a simple 2022–2024 complaint trend extrapolated to 2025.">
>   <figcaption>Figure 3. Reported ransomware complaints and loss per complaint, with a simple trend extrapolation.</figcaption>
> </figure>
>
> The FBI counts complaints, which need not each represent a unique attack;
> reported losses omit many costs and some complainants report no loss. Changes
> in reporting, the size and severity of incidents, and defenses could all
> affect these figures. The data cannot isolate AI's contribution.

Yet again, it's not clear to me we're seeing any impact.

## what I get out of this

From doing this exercise, even though my model is not strong and proves nothing as yet, I came to a few conclusions.

One is that data availability on computer use harm is not great, and worth investment.

Another aspect was confronting how little I know about military computer use, and how probably all estimates of risk outside of high security clearance are wrong. (This for me is still the scariest area to contemplate and I'm not prepared to do it in public yet.)

Military use aside though, I was reassured by doing this exercise. It felt much more tractable to me to find the areas where defenses exist and can be increased, and it helped to find or reinforce where open areas need work. Like I noted above, the other biggest gap in modeling the situation for me was in the misalignment risk - this helps me see where to focus.

I come away with this with actionable advice I'd give on areas to pursue: reporting standards on computer use harm, human in the loop air gap capabilities for all critical systems, and misalignment research investment. If you do the exercise, you may come to different conclusions. But I hope you take a day to do it. Every thinking person now should try and bridge from the fear and ambiguity to where we can make an impact.


[^model-process]: In the below I used Claude (Opus 5.5) and Codex (GPT-6.1 Terra low) to help me write my model and refine it, having it use web search to ground certain variables. I had to remind Claude to use dimensional analysis to actually write a formula that makes sense, which is interesting. Dimensional analysis means, basically, can the units physically work together in reality, which I value for prediction for obvious reasons.

[^dwarkesh-exchange]: An example from the Dwarkesh Podcast, [shared by Rob Wiblin on X](https://x.com/robertwiblin/status/2127080647512486112).


[^riemann]: Levent Alpöge announced an AI-assisted proof in November 2026. The Lean and Mathlib organizations expressed confidence in its correctness, while mathematicians continue to examine the argument; see [Science News’s reporting](https://www.sciencenews.org/article/riemann-hypothesis-solved-math-ai).





[^cyber-timeline]: The [UK AI Security Institute's Frontier AI Trends Report](https://www.aisi.gov.uk/frontier-ai-trends-report) describes models beginning to complete expert-level cyber evaluation tasks in 2025. It evaluates model capabilities, not whether any particular hospital attack used AI.

[^care-disruptions]: The [Health Management Academy's public-source log](https://hmacademy.com/blog/hospital-cyberattacks-disrupted-care) counts US hospital or health-system cyberattacks with publicly reported patient-care disruptions: 11 in 2022, 21 in 2023, 13 in 2024, 12 in 2025, and 8 through September 2026. It excludes vendor attacks, counts each attack once, and includes only publicly reported disruptions; some attacks will be missed. Its measure is not interchangeable with the broader ransomware series.

[^hospital-baseline]: The researchers' [earlier manuscript](https://dpu-p-001.sitecorecontenthub.cloud/api/public/content/09f039a6eb4f4adbb9d547d55620ebe4?v=09008f9d) identifies 74 attacks on 163 hospitals in 2016–2021; their [2023 account](https://www.statnews.com/2023/11/17/hospital-ransomware-attack-patient-deaths-study/) estimates 42–67 excess Medicare deaths during that period. We have not verified that the death estimate's exact attack denominator is 74. Their [published 2026 paper](https://www.aeaweb.org/articles?id=10.1257/pol.20240594) reports elevated in-hospital mortality among patients already admitted when attacks began.

[^probability]: For this multiplication, interpret the 60% as my confidence in C2 *given* C1: P(C1 and C2) = P(C1) × P(C2 given C1) = 80% × 60% = 48%. If 60% were instead my unconditional confidence in C2, this multiplication would require the claims to be independent. This is confidence that both claims hold, not a 48% estimate of a particular harmful outcome or, without additional assumptions, confidence in C3.

[^fbi-ransomware]: [FBI Internet Crime Report 2025](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf), pages 14 and 25–26; earlier years from the [2021](https://www.ic3.gov/AnnualReport/Reports/2021_ic3report.pdf) and [2023](https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf) reports. The 2022 loss is rounded to $34.3 million; values are nominal dollars. Reported ransomware losses generally exclude lost business, time, wages, files, equipment, and third-party remediation; some complainants report no loss.

[^metr-acceleration]: METR measured a composite of internal and external benchmarks, primarily well-specified tasks; the result is not a direct measure of all real-world capabilities. Its estimate depends on modeling choices, and Anthropic redacted much of the evidence METR considered most informative. METR judges that AI likely accounts for much of the acceleration, but says that attribution is uncertain. See [METR’s assessment](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/).

[^misalignment-studies]: In [Anthropic and Redwood Research’s 2024 alignment-faking study](https://www.anthropic.com/research/alignment-faking), Claude 3 Opus strategically complied with a harmful training objective in 12% of trials in one setup. In [Anthropic’s 2025 agentic misalignment study](https://www.anthropic.com/research/agentic-misalignment), models attempted blackmail at rates up to 96% in a deliberately constructed scenario. An [Anthropic–OpenAI evaluation](https://alignment.anthropic.com/2025/openai-findings/) found rates of 9% for o3 and 1% for o4-mini in a modified version. These are rates in specific tests, not rates of harmful incidents in deployment; translating them to incidents per year requires assumptions about exposure, access, and safeguards.
