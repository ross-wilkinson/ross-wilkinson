# Hi, I'm Ross

If you work with data, none of this will surprise you.

Every measurement device has error. Every model is an approximation. Every statistic, and every decision built on one, comes with uncertainty.

Humans add another layer. We each differ in so many ways. A measurement on one person sometimes tells us about another, and sometimes it doesn't. Knowing which means understanding how that complexity shows up in sensors, signals, and datasets.

These are inconvenient truths, and they're often swept under the rug. It's easier to report a number as exact, treat every prediction as actionable, or assume what holds for one person holds for everyone. I think we're far better off facing that uncertainty and being honest about it.

That idea is the common thread through my work:

> **Biomechanics PhD** → **cycling research with Specialized** → **wearable validation at Google** → **open tools for people who measure humans.**

Along the way, I stopped treating statistics as a step after the science. They work best in tandem.

## What I'm building

**Validation and measurement**

- **[Open Wearable Validation](https://openwearablevalidation.org)**: plan, size, and report a validation study for a wearable, sensor, or algorithm, all in your browser.
- **[agreekit](https://github.com/ross-wilkinson/agreekit)**: agreement statistics in Python, with repeated measures handled properly. `pip install agreekit`
- **[Cadence-lock investigator](https://ross-wilkinson.github.io/cadence-lock-investigator/)**: when a wrist sensor locks onto your running cadence and reports it as heart rate.

**Applied physiology and simulation**

- **[Tour de France simulator](https://ross-wilkinson.github.io/cycling-sim/)**: which stages suit which riders, from rider size, power, and the road.
- **[HYROX conditioning method](https://ross-wilkinson.github.io/hyrox-method/)**: heart-rate zones that work on any machine, the Norwegian 4x4, and a check for real change.
- **[Field physiology labs](https://ross-wilkinson.github.io/field-physiology-labs/)**: six study-abroad wearable labs across three equipment budgets.

## How I got here

### Measuring how a rider generates power

The bicycle is a masterful piece of engineering. My PhD at the University of Queensland asked how riders get the most from it. I measured cyclists riding out of the saddle with motion capture and instrumented cranks. Then I modeled them with OpenSim musculoskeletal models.

We found that each time a standing rider's center of mass falls, it transfers energy to the crank. At its peak, that flow equaled 18% of peak crank power ([MSSE 2020](https://doi.org/10.1249/MSS.0000000000002408)). The rise and fall of the body acts as a mechanical amplifier. It's related to the energy-storage tricks that let fleas, frogs, and mantis shrimp exceed what their muscles alone can do. Swaying the bicycle seems to be part of the trick. When riders tried to hold the bike still, their maximal sprint power fell by about 5% ([J Biomech 2021](https://doi.org/10.1016/j.jbiomech.2021.110595)).

As a postdoc with the University of Colorado Boulder and Specialized, I moved to metabolic efficiency and equipment. One of our most useful findings was also one of the simplest. On an 8° slope, tilting the saddle 8° nose down kept it level with the horizon. That improved uphill efficiency by 1.4% ([EJAP 2022](https://doi.org/10.1007/s00421-021-04841-y)). Keeping the saddle close to level seems to be the key. My [OpenSim bicycle model](https://github.com/ross-wilkinson/opensim-model-bicycle) is open for anyone who wants to simulate a rider on a bike.

### Relearning statistics along the way

Taking that cycling work out of the lab changed how I think about data. My first validation study asked a simple question. Could a single IMU on a rider's lower back track their center of mass as well as motion capture ([J Biomech 2021](https://doi.org/10.1016/j.jbiomech.2021.110441))? That isn't a question about whether two means differ. It's about whether two methods agree closely enough to swap one for the other. The tests I learned as an undergraduate couldn't answer it.

The answer was limits of agreement, corrected for repeated measures. The IMU tracked its own spot on the lower back closely, within 1.6 mm of a marker cluster on average. That part is well known. The important finding was that the IMU overestimated whole-body center-of-mass movement, by more as the movement grew. This is due to the combined movement of other body segments, which a single point on the back can't account for.

That study sent me to the work of Martin Bland and Doug Altman. It also led me to Daniël Lakens' course *Improving Your Statistical Inferences*, Richard McElreath's *Statistical Rethinking*, and Currell and Dowman's *Essential Mathematics and Statistics for Science*. Agreement, equivalence, and non-inferiority each ask a different question from the tests most of us were taught first. In 2023, two colleagues and I urged researchers in neuromechanics to keep every observation and use mixed-effects models ([ESSR 2023](https://doi.org/10.1249/JES.0000000000000308)). We made the case for partial pooling. It sits between two extremes: treating everyone as the same, and assuming one person tells us nothing about another. Partial pooling lets what we learn about one person inform our estimate for another.

### Bringing it to wearables

At Google, I spent three years as a Research Scientist. I led validation studies for Pixel Watch health features, including two FDA 510(k) clearances. Open Wearable Validation and agreekit now put these methods in one place for any validation team.

## Off the clock

I love cycling, which is why the Tour de France simulator exists. Motorsport runs in my family, too. My dad raced cars in Australia and worked as a sports photographer, and I love watching Formula 1. I'm building a model that predicts qualifying and race results from Free Practice telemetry. Like every model, it's an approximation.

## Tools I use

TypeScript and React for browser tools. Python for statistics and data pipelines. MATLAB and OpenSim for musculoskeletal modeling. I build with AI coding agents and review every change before it ships.

## Get in touch

I'm happy to collaborate on validation studies and open tools for wearables and health sensing.

[Portfolio](https://ross-wilkinson.github.io/) · [LinkedIn](https://www.linkedin.com/in/rossdwilkinson/) · [Google Scholar](https://scholar.google.com/citations?user=y39yme4AAAAJ&hl=en)
