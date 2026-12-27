---
title: "The GPU Is No Longer the Expensive Part to Print"
dek: "Nvidia's chips now take an estimated 6–9% of the world's EUV lithography capacity, up from about 1% in 2023, according to Epoch AI. The interesting part is not the share. It is which half of the chip is eating it."
date: 2026-12-27
image: "/images/the-gpu-is-no-longer-the-expensive-part-to-print.webp"
---
The interesting thing about Nvidia's EUV footprint is not that it grew. Everything about AI hardware grew. It is that the memory passed the processor.

Epoch AI estimates that making Nvidia's flagship AI chips took about 0.7 million EUV exposures in 2023 and about 13 million in 2026. One exposure, in Epoch's definition, is a single silicon wafer passing through an extreme ultraviolet lithography scanner once to print one layer of circuitry, including exposures lost to defective dies and repeats. Divided by Epoch's estimate of world EUV capacity, that is roughly 1% of the planet's chip-printing capacity in 2023 and 6–9% in 2026. The quarterly file is more specific: 0.54% in the first quarter of 2023, 6.78% in the first quarter of 2026, and a forecast 8.66% by the second quarter of 2027, all Epoch AI estimates published December 22, 2026.

That sounds like a story about GPU dies getting bigger. It isn't.

## Memory did the growing

About 60% of the increase in Nvidia's EUV use since 2023 came from high-bandwidth memory, according to Epoch AI. HBM was about 2% of Nvidia's EUV exposures in 2023. It was 48% in the fourth quarter of 2024, passed the logic dies in early 2025, and reached about 58% in 2026, on Epoch's central estimate, with a yield-sensitivity range of roughly 44% to 66%.

Two mechanisms stack. First, each chip carries more memory: HBM capacity per Nvidia chip rose from 80 GB in the H100 generation to 288 GB in the current generation, per Epoch's accounting. Second, memory itself moved onto EUV. The H100's HBM3 needed almost no EUV layers. The HBM3E and HBM4 generations made by SK hynix and Samsung use processes with four to seven EUV layers, according to Epoch. So the memory did not just get larger. It started competing for the same scarce scanners as the logic it sits next to.

The logic share still grew — from 0.53% of world EUV capacity in early 2023 to 2.89% in mid-2026 in Epoch's quarterly data, a 5.4-fold rise. Memory went from 0.01% to 3.96% over the same span. One curve is steep. The other started at zero and overtook it.

For builders, the takeaway is practical: when someone quotes you a GPU price or a cloud hourly rate, a growing share of what you are renting is not compute. It is printed memory, manufactured on the most constrained machines in the semiconductor industry. The token bill has a lithography line item now, whether the invoice shows it or not.

## One company, one scanner maker

The denominator matters as much as the numerator. ASML builds every EUV scanner on the planet. Epoch estimates world capacity from ASML shipment figures and a range for exposures per machine; ASML recognized 53 EUV systems in sales in 2023, 44 in 2024, and 48 in 2025, per ASML's own figures as compiled in coverage of the Epoch release. World capacity grew roughly 24–25% in 2026 on Epoch's estimate, while Nvidia's total exposures grew about 72%. Demand is outrunning the only factory that can relieve it.

And the 6–9% figure understates Nvidia's weight where it actually prints. The comparison is against all EUV scanners worldwide, but only TSMC, SK hynix, and Samsung print Nvidia's chips. Nvidia's share of those three suppliers' EUV capacity is necessarily higher, and Epoch has not estimated it. The queue you stand in for an accelerator allocation is not the world queue. It is a three-fab queue, and Nvidia is near the front of it.

This is the hardware bill underneath the local-inference argument that runs through this publication. Running a model on your own card avoids the per-token meter, but it does not avoid this market. The card you buy, the memory on it, and the next generation you are waiting for all draw on the same scanner pool. When HBM consumes 58% of Nvidia's EUV exposures, memory capacity — not logic — sets the pace at which new accelerators can exist at all. A shortage of printed memory is a shortage of GPUs, with extra steps.

## What the estimate is, and is not

None of this is a disclosure. Neither Nvidia nor TSMC, SK hynix, or Samsung publishes EUV exposure counts; every share here is Epoch AI's model, built from its AI chip sales data and estimated exposures per chip. Chip yields are not public, and Epoch names logic yield as the largest single uncertainty: it assumes roughly 44% to 78% defect-free logic dies depending on generation, up to two thirds of defective dies salvaged into lower-spec products, and about 7.5% extra exposures for rework. EUV layer counts for Nvidia's custom processes are inferred, giving an 11-to-16-layer range. Epoch also dates exposures two quarters before chip sales, so exposures from the second quarter of 2026 onward rest partly or wholly on forecasts of Nvidia's sales. Two of the four quarters behind the 2026 figure are forecasts, not measurements.

That is a wide error bar, and Epoch prints it: 5.8% to 8.9% for 2026 at the 5th-to-95th percentile, widening to 6.3% to 11.0% for the first half of 2027. But the direction survives the uncertainty. Under the alternatives Epoch tested, Nvidia's 2026 exposure growth stays between roughly 60% and 79%. The exact share is arguable. The crossover is not: memory passed logic, and it did so because capacity per chip tripled while memory manufacturing moved onto EUV.

The Hacker News discussion, which put the story near the top of the front page on December 27 with 287 points and 198 comments at fetch, treated it as a capacity story. It is better read as a composition story. For three years the industry described the AI bottleneck as compute, then as memory bandwidth, then as power. Epoch's numbers add a quieter one underneath all three: the machines that print the memory are now the majority of Nvidia's claim on the scarcest tool in chipmaking.

You can optimize kernels, quantize weights, and cache your way to a smaller bill. You cannot print your own HBM.

Source: [Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share)
