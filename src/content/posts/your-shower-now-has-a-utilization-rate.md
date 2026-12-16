---
title: "Your Shower Now Has a Utilization Rate"
dek: "Superheat put two RTX 4090s inside a 50-gallon water heater and priced it at $799 a month. The advertised $199 net cost depends on strangers renting your GPUs, every month, at the maximum rate."
date: 2026-12-16
image: "/images/your-shower-now-has-a-utilization-rate.webp"
---
The interesting thing about Superheat's I2C is not that a graphics card can heat water. Anyone who has run a local model in a small room already knows that. It is that the water heater now has a utilization rate, and your shower is downstream of it.

The I2C, a prototype Superheat plans to show at CES 2027 from January 6 to 9, is a 50-gallon electric water heater with a serious computer bolted on top. Per Superheat's own spec sheet, the CES prototype carries two Nvidia RTX 4090s with 24 GB of VRAM each — 48 GB in total — a 16-core Ryzen 9 9950X3D, 128 GB of DDR5-6000, and 6.5 TB of NVMe storage. A liquid loop carries GPU heat through a heat exchanger into the tank, which tops out at 60°C, where a physical thermostat cuts off. Backup heating keeps the water hot when there are no compute jobs or the internet is down. The Hacker News discussion reached 140 points and 141 comments at the time of this writing, which is roughly the correct ratio of curiosity to disbelief.

That spec sheet is not a joke. Forty-eight gigabytes of VRAM across two cards is a real local-inference machine, the kind of setup builders price out when they want to run large quantized models without a per-token meter. The joke, if there is one, is in how you pay for it.

## The guaranteed number and the hoped-for number

Superheat lists a monthly payment of $799, plus a $4,000 pre-order deposit that its FAQ says is fully refundable before shipment is confirmed. Against that, the company estimates you could earn up to $600 a month in computing credits by renting the GPUs out through its marketplace, for an advertised net cost "as low as $199 a month."

Read the footnote, because Superheat, to its credit, printed it on the same page. Actual payments remain $799 a month. Computing credits are variable, not guaranteed, and depend on operating conditions and computing performance. Actual net costs may be higher. The earnings estimate — up to $7,200 a year, $72,000 over the unit's estimated lifetime — is based on GPU pricing as of October 20, 2026, per Superheat, and the company says actual earnings may vary and are not guaranteed.

So the structure is simple once you separate the two numbers. The $799 is a bill. The $600 is a hope. The $199 is the difference between a bill and a hope, presented as a price.

Run the best case honestly. If the credits hit the maximum $600 every single month, you still pay $199 a month, which is $2,388 a year — TechSpot's arithmetic, and it checks out — for a water heater, before electricity. Over the roughly ten-year lifespan Superheat estimates for the unit, that is $95,880 in payments against $72,000 in maximum lifetime credits, again before electricity, and assuming the credit rate never falls. Whether the $799 a month ever pays the machine off, or whether you own it at the end, is not stated on the product page. There is no purchase price. There is a payment, a deposit, and a marketplace.

## Electricity is the third meter, and it is yours

Then there is the power bill, which belongs entirely to the homeowner. Superheat lists a power rating of 4,200 W for the unit and has not published typical consumption. The two RTX 4090s alone account for about 900 W of rated power, per Chip Dispatch's coverage of the announcement. If those cards ran flat out around the clock — which is what earning maximum rental credits presumably requires — that is 0.9 kilowatts times 24 hours times 30 days, or roughly 648 kWh a month, before the CPU, the pumps, and the backup element draw anything. At an illustrative twenty cents per kilowatt-hour, that is about $130 a month on top of the $199 best-case net. Your rate will differ. The direction will not: the electricity is not in the advertised number, and it is not small.

This is the part of local inference that never fits in a headline. The hardware is a one-time cost people can picture. The electricity is a meter that runs while you sleep, and in this design it runs hardest precisely when the machine is earning. A GPU that is rented out is a GPU at full draw. A GPU that is idle is cheap and earns nothing. The earnings and the power bill are the same event, measured from opposite sides.

## A tank is a battery with a lid

The thermodynamics have a catch too, and it is a physical one. A 50-gallon tank at 60°C is full — not of water, of heat. Superheat's spec sheet lists a recovery rate of 28.6 gallons per hour at a 33.3°C rise, and a hard thermostat cut-off at the maximum temperature. Once the tank is at temperature and nobody is showering, the heat from two hard-working GPUs has nowhere useful to go. It must be rejected somewhere, or the compute must slow down.

Superheat's FAQ says ventilation is required, which is an honest admission that the utility room becomes part of the cooling system. But the page does not explain the mechanism in detail: whether the cards throttle when the tank saturates, whether heat is dumped to room air, and what that does to the rental earnings in a warm month when the household uses little hot water. That matters, because the earnings model assumes the GPUs are available to rent, and the heating model assumes the tank can absorb their output. Both cannot be maximized at once in July.

None of this makes the idea stupid. Waste-heat recovery is real engineering, and Superheat's earlier H1C did the same trick with Bitcoin mining. A data center's heat heating a swimming pool is a known, working pattern. The question is scale and duty cycle. A pool is a large, steady heat sink. A household tank is a small, intermittent one, and the compute attached to it wants to run constantly to earn. The mismatch between when heat is produced and when hot water is wanted is the whole engineering problem, and a prototype page does not solve it.

## Old cards, new rent

There is also the hardware itself. The RTX 4090 launched in 2022 and Nvidia has ended production, as the announcement coverage notes. Superheat says the GPUs are modular and replaceable, which is the right answer, but it raises the obvious question of what a replacement costs and who pays — the page does not say. The expected lifespan is given as approximately nine to ten years, explicitly an engineering estimate, not a warranty. Warranty terms, noise figures, certification details, and marketplace payout fees and frequency are all unpublished at this stage. That is normal for a CES prototype. It is also a long list of unknowns attached to a $799 monthly commitment.

For builders, the takeaway is practical: this is the local-inference bill with the packaging removed. Two 4090s, 48 GB of VRAM, and the electricity to feed them were always the real cost of running serious models at home. Superheat just moved that cost into the utility room, converted the waste heat into showers, and replaced the purchase price with rent — rent that only looks reasonable if a marketplace of strangers keeps your cards busy at October 2026 prices for a decade.

There is a version of this idea I would use. Heat recovery from home compute is sound, and a machine you own outright, running your own models, heating your own water, is a genuinely elegant loop. But that is not what is being sold. What is being sold is a guaranteed payment against unguaranteed credits, on discontinued cards, in a tank that fills up.

Your shower should not have a utilization rate. The moment it does, you are not the customer. You are the data center, and the rent is due either way.

Source: [This $799-a-month water heater uses two RTX 4090s to heat your shower and run AI workloads](https://www.techspot.com/news/114988-799-month-water-heater-uses-two-rtx-4090s.html)
