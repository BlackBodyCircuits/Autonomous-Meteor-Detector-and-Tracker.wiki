Questions for Dr. Herd

Q: Take us through how you would hope to use this device?
A: GFN applications mostly. want to get to meteorites quickly! faster is better

Q: We plan to deploy this on a tripod, any problems with that?
A: current cameras currently attached to some type of static object, attachment points on back of enclosure that we use, secured to something solid, to avoid vibration or wind
tripod fine if sturdy

Q: Where would you deploy this device? In your backyard, or out in the bush?
A: coverage on map - need good coverage
prototype in miquelon lake to get side by side
most places deployed are networked, some on cellular network - both capabilities
up on roof next to existing observatory, plugged into their network
matheus ranch, grey owl use air currents(?) data cards

Q: How weatherproof is weatherproof? Is there any weather type that you wouldn't expect to deploy this device?
Waterproof vs. water resistant?
A: waterproof is how they are now, test one on tory is waterproof, have some more insulation inside
if enclosed, enough heat generated to keep warm
shorter lifetime of our components is probably becuase of our weather changes
austrialian uses sun shades to keep cool, we see extreme weather ranges

Q: Will the device be brought inside every morning after being deployed? How long is it expected to be deployed/outside?
A: leave out for several years, ideally in a static spot, only go out to service, otherwise they're networked and can be checked remotely
- we're hoping to use internet to monitor devices, prototype is really a camera to stream data to online ML model
- with more connectivity, worth looking at "streaming" model
- cost of having cellular access, monthly data service, cost of pulling data

Q: The All-Sky Fireball network mentions it observes meteors that are brighter than Venus.
Is there a similar parameter for the meteors this device will detect?
A: any fireballs! detection limit in paper about GFN, legacy information from plots there about detections
- ability to pick up faint or bright objects
- long exposure times allow bright fireballs to cut out starts, can go back to 
- dynamic range of camera should show background starts, multiple exposures(check previous exposure) from the night to see trajectory
- fireball is particularly bright meteor, these are not specifically meteor cameras
- meteor is any size of flying object
- we're looking for larger, brighter stuff



NOTES FROM FIRST MEETING
- Can email postdoc(Nick, Steven knows) about seeing working Desert fireball network camera - it's in his lab
- part of global fireball network, part of western canada
- need high precision on timing of fireball, relatively easy to deploy
- upgrades to hardware would be great, drivers showing age
- improvements to how fireballs are tracked
- most interested in possible meteorites
- multiple cameras can triangulate, which hasn't happened before the global network
- projected fall zones -> tried in August
- observations can show fallzones or orbits
- could see fireball from top of Tory, despite light pollution
- other camera from miquelon
- shutter leads to "string of pearls" - with 30 second exposures
- from two cameras we can predict trajectory
- utility is seeing where meteorites drop to get them as quickly as possible
- can also determine orbits from some of this data (application)
- desert fireball network - observations from 3 different observatories will automatically alert someone
- doorbell cameras, civilian viewers, query observatories to see if we have any data to process
- want larger dataset, more cameras to hopefully detect more fireballs?
- if better timing data can be gotten cheaply, instead of with DSLR lenses with 30 second intervals, that would be great
- have a few cameras spread throughout Alberta, want overlap between cameras to determine where meteors fall, less overlap to determine possible orbits
- dark red - 75km range
- meteorite found using 2 observation posts and other data from security cameras led to finding
- digital DSLRs are showing age - requiring repair or replacement
- hoping for more durable or cheaper alternative

- Rasbperry pis as cheaper alternative
- most expensive component - digital LSR, hard to get one
- data reduction and cost reduction

diagnostic mode?
- issue - lots of downtime, even ones in lab.
- trying to diagnose is tricky
- in field, although intended to be automated, will check after hearing about fireball
- it's been down for 3 weeks and we didn't know
- w/o regualr intervention, can go down w/o knowing
- error checking vs. diagnostic mode - way to check in to indicate if something needs attention
- "camera obstruction" could be a status, "angle off"
- status messages can be done, diagnostics(and self-resolving them) could be trickier
- remote diagnostics would be very helpful - error or something needing following up on

data for training?
- might have access to desert fireball network data
- lots of data stored on Alberta camera hard drives
- hard drives get full - mostly overwrite, but could be useful to hold data
- Tory building - light pollution, will have 2 full drives soon
- machine learning to get true positives, requires lots of training data
- ML methods are brittle, requires data that is similar to what we'll see in the wild, hence why Alberta data is ideal
- will have access to data
- we have images of blank sky
- 30 second exposures all through the night, lots of blank sky images, all stored on board
- video camera that is triggered under certain conditions, some kind of threshold, triggered to take video

Other data? raw images? labels of data? position, time?
- positional data and orientation known from cameras
- date and time code as well
- thumbnail and high resolution image
- send question as email to find more details

mostly autonomous, how are you doing current detection?
- not autonomous, typically query when there is an event someone else observes
- originally, in Australian outback, it will trigger notice there'll be an event, but requires multiple(3) observatories to get a hit to notify team

showed our basic housing
- ideally hobbyists could get these devices to increase coverage
- lots of volume, limited budget
- hopefully they can take what we make

will get in touch with postdoc Nick to see about seeing cameras
send questions about data collection, he'll forward to other project members
3 weeks to a month to talk again?