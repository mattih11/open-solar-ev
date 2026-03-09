# open-solar-ev
Open Source architecture to provide modular solar charging for all EVs (electric vehicles) with standardized charging plugs. 

## Combine solar power with EV charging
I want to publish and document my idea to charge EVs with solar off-the-shelf technology while keeping the design modular and independent from manufacturers. 

### Accessibility of solar power
Solar power can really help to achieve energy independence. As solar modules are getting cheaper, as well as other infrastructure, like MPPT controllers, inverters, cabling, and with the rise of balcony solar stations, it seems like a nice possibility to gain control over your own energy distribution.

However, not all of us have a big roof, or a balcony that we are free to mount or attach solar panels to. So i came up with a nice idea to leverage vehicle's roofs to collect power. We all know that this idea is not new and a lot of solutions exist, e.g. for camper vans or integrated EVs. This solutions are usually quite expensive or not really easy to integrate, and especially the CanperVans only use their solar power for driving utilities, like electricity for daily life accessories (laptop, light, fridge, stove, heating...). 

### Value of energy types
This is typically not ideal when we think about how to use our energy, looking at different efficiency factors.

If you look at your typical combustion engine:
- you extract energy from fossil fuels (in combination with the atmospherical oxygen in the air)
- you transform temperature and or pressure differences in a thermodynamic cycle (carnot cycle, Otto, Diesel) into mechanical motion
- this motional energy or work can be utilized to drive your vehicle
- Studies and long term experience show typical efficiencies of around 25-40%
- additional overall efficiency can be gained when using the dissipated heat, e.g. for heating the vehicle, as we all know from our typical car radiators.
- EVs however use electric energy rather than fossil fuels which can be transformed into motion with efficiencies around and above 90%

## Energy independence of EVs
As we all know, solar panels are able to provide electricity directly, using the invverse peltier effect. This is great, cause electric energy can be seen as high quality energy, when creating motion. This is a great motivation for bringing EVs to the marked. Storing electric energy gives us already **high quality energy**, that can be converted to motion with high efficiencies, however, storing electricity was tough for quite a time. Energy densities of batteries are not comparable to those of fossil fuels. This means that a typical 30kg of gasoline can bring you much further than a fully charged 30kg of "battery". However, this technology vecame better and we finally reached quality and price that can charge quickly, is cheap enough and stores enough energy that we don't spend half of our time at the charging station when traveling further than to our next supermarket and back (for me it would probably be "the Baumarkt" and back).

Whoever already charged his EV (or a rental, in my case) also realized that charging with public infrastructure is still quite expensive. I saw prices vary from around 60 to 90 cents per kilowatt-hour - at home inoay less than 30. That's quite a difference. Thinking about people that have their roofs full of solar panels makes mena bit jealous. They can likely drive for free half the year (of course, excluding insurance and repairs, parking tickets and speeding).

For me this is one of the most fascinating things about EVs: The user is free to use their energy source of choice:
- if you are okay, with the devastating state of climate change and environmental risks, you can still charge your car with energy from the nearest coal or gas plant which will have the most optimized technology to extract most of the energy of fossil fuels, way more than your combustion engine could ever do!
- if you like nuclear power plants, and think, storage of nuclear waste is not a deal, you can charge your car with that energy by changing your electricity provider's contract.
- You could charge your car whenever energy is cheap and wait until this is the case, if you have a dynamic electricity contract.
- And one of the biggest motivations for me: You can use renewable energy sources, that are becoming cheap and environmentally friendly, gaining independence from long and partly instable energy supply chains while saving the environment.

## Off-the-grid charging and open source charging infrastructure

Sometimes shifting to EV infrastructure and renewable energy has challenges:
- buearocratic and political barriers that are not easy to overcome when connecting to your local energy grid
- availability of energy storage capacity when utilizing solar power from private or public roofs
- availability of roof area for everyone who wants to have solar power on their roofs

## Solutions: off-the-grid open source charging infrastructure and off-the-shelf, high compatibility mobile solar power.

Using solar power on private roofs efficiently has challenges as mentioned above. But there are solutions. Comparing prices of public charging infrastructure with private and industrial electricity prices shows a big gap. Also you may not be able to use your solar power capacity when the sun is shining full-blast on your roof. In house energy storage is expensive and amortization takes long. The solution:
- provide open source off-grid private EV chargers to the public whenever the positive energy balances otherwise just vanish into the public grid with low revenue to collectively share EVs storage capacity and benefit house owners and EV owners.
- Provide off-the-grid mobile solar power solutions that integrate smoothly with existing charging infrastructure and standardized charging protocols and hardware (plugs, cables, ...)

## Modular solar power on EV roofs

To make things cheap and easy I think there is a solution to everyone who doesn't own a roof but an EV:
- mobile solar modules for campervans got cheap and are broadly available
- Inverters are able to provide electricity compatible with household power outlets and plugs while using excess wnergy to change batteries, typically used to drive accessory electricity in campervans.
- Combining this with EV charging infrastructure can help to also utilize EV roof solar power to charge excess energy, not used for accesories, nor charging supply batteries to independently generate energy for driving.

That's actually quite simple:
- solar panels on the roof feed the solar inverter
- it's connected to a buffer battery and an (optinal additional) inverter that creates charging compatible electricity (cutrent, voltage)
- Whenever the EV is in standstill, the buffer battery and solar panels can drive the charging of the EV's drive battery.

This can be done with off the shelf components, when just plugging in a household EV charger to an inverter, whenever parking the car.

## Useful and comfortable addition
My idea is to provide an intermediate Plug, that can be added to a typical EV charging socket. It allows for plugging in external chargers still, where it just feeds through charing currents to the EVs socket, but when nothing is attached it can charge using solar and (optional) backup batteries. Thus giving charging with solar energy, either directly or buffered without additional manual steps.

an itteligent control can also manage when to drain buffer batteries for full EV charge and when to keep for later use (campervans may beed supply battery power, so you may not want to drain supply batteries when going into the wild)

**Standardized charging infrastructure is the key access to independent EV charging**

this can be used for mobile cases, e.g. EV-roof charging, but this technology also opens a door to private off-grid charging infrastructure!
