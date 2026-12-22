# The Game-Dev Guide
*How to think about games, build one with AI & still have it run when someone plays it properly*

I want you to picture a guy who’s spent the last three nights after work building a ridiculously efficient little shipping yard.

He’s moved the warehouse twice. He’s laid out all his conveyors, bought a second crane & figured out that if he unloads two boats in a particular order, the trucks can get in & out without ever having to wait.

He calls his buddy over to show him.

The second boat pulls in & the game starts running like shit.

Now, we could probably fix some of that by limiting him to one boat. I’d imagine you can see the issue with that suggestion.

**We just spent three nights teaching this guy how to get a second boat.**

I think this is where a lot of conversations about optimization should start. What’s the player going to do if they actually enjoy the game? How good can they get at it? What happens to the game once they do?

That last question is a hell of a lot cheaper to answer while the warehouse is still a rectangle on a piece of paper.

I’m going to use a fictional harbour throughout this guide. We’ll make some decisions, get a few things wrong on purpose & work through how we’d catch them. You can do this on your own with an artificial intelligence (AI) assistant. When I talk about design, programming, art or testing, you can be the same person doing all four on different nights.

**Jump to** [What players take away](#what-did-i-get-out-of-playing-it) · [Game feel](#does-the-crane-feel-heavy-or-does-it-feel-broken) · [Feature, loop & vertical slice](#how-small-can-the-test-be) · [Playtest sheet](Production/Playtesting.md)

[1. The first decision](#1-what-would-you-actually-enjoy-doing) · [2. A short history](#2-how-much-game-can-you-fit-in-there) · [3. Genre & style](#3-six-games-on-the-same-wharf) · [4. Systems](#4-who-owns-the-fish) · [5. Working with AI](#5-what-id-actually-ask-the-ai-to-do) · [6. Building it](#6-the-first-playable-night) · [7. Optimization](#7-how-many-crates-are-there) · [8. Playtesting](#8-watch-what-they-blame) · [9. Production](#9-the-second-harbour) · [10. Release](#10-the-save-you-didnt-make)

---

## 1. What would you actually enjoy doing?

“I want to make a game where you own a harbour.”

Alright. Why?

I could easily get behind spending an evening designing a port. I could also enjoy sitting in a tugboat trying to bring a ship in through a narrow channel during a storm. I have very little interest in filling out the paperwork associated with either of those jobs.

Somebody reading this probably thought the paperwork sounded interesting. Give them a cargo manifest, a suspicious weight discrepancy & a captain who’s in an awful hurry to leave, and honestly, I’d probably play that as well.

We’ve already come up with three different games & we haven’t left the dock.

If I asked an AI to plan my harbour game at this point, I’d likely get a fairly reasonable list of things you’d find in a harbour. Chances are I’d spend a good portion of my time building things all three games could use. The first thing I need to figure out is which of those three games I’d be disappointed to lose.

For this one I want the satisfaction of watching something I designed work. Specifically, I want to see a truck drive straight through a spot where I used to have a lineup halfway down the road.

That gives us somewhere to start.

### Give me a problem I can understand

A fishing boat’s coming in. The truck leaves at six. There’s a load of steel sitting on the wharf & I only have enough power to run the crane or the freezer.

How long can I shut the freezer off before I ruin the fish? Is the steel in the way? Can I move it before the boat gets here?

If you caught yourself trying to figure out how to do that, we’ve got something worth trying.

Now imagine I’ve hidden the time, the temperature & the truck schedule. You turn on the crane. Five minutes later the game tells you that you lost $800.

How exactly were you supposed to know that was going to happen?

The interesting part of that decision was working out how far you could push it. We took away the information you needed to do that. Adding a tutorial explaining that fish spoil would be a pretty poor fix.

### Where should the player spend their time?

I hear people talk about respecting the player’s time & most of the time I agree. I think we have to be a little more specific about which part of their time we’re talking about.

I might happily spend an hour rearranging a production line to save twelve seconds per delivery. If I have to open three menus to rotate each piece, I’m going to be annoyed about it well before that hour’s up.

In a game about operating heavy equipment I might want separate controls for the boom, hook & cable. In this one I’d like to tell the crane where the steel goes & get back to fixing my traffic problem.

Write down the thing you’d willingly spend an hour doing. Then write down everything the player has to do to get back to it. There’s a good chance you’ll find something to cut from the second list.

### What did I get out of playing it?

Say I sit down after supper, play your game for twenty minutes, turn it off & go do something else.

Was your game any good?

You’d have a hell of a time answering that from the twenty minutes.

I might have spent fifteen of them trying to find the guy I was supposed to talk to, given up & uninstalled it. I might have had a great time, finished a run & gone to bed exactly when I’d planned to.

I think it’s worth figuring out what you’d like somebody to be able to say about your game once they’ve shut it off.

#### I want to know what happens to these people

Take [The Witcher 3: Wild Hunt](https://www.thewitcher.com/us/en/witcher3). There’s a lot there for somebody who enjoys the challenge of hunting a monster, figuring out how to fight it & getting better at it. What I find particularly interesting about a fantasy role-playing game (RPG) like that is how much of the appeal you can explain to somebody who enjoys a good book.

You can get involved in somebody else’s problem. You get to know the people involved, form an opinion of them & decide what you’re willing to do about it. There’s a pretty substantial difference between reading about a character making a questionable decision & sitting there with the controller in your hand trying to justify the one you just made.

Then there’s the part where you come over a hill, see the light coming through the trees, hear the music change & slow down to have a look.

What did you earn for doing that?

I’d argue you got quite a bit out of it. Somebody went to a considerable amount of trouble to make a place beautiful, eerie or interesting enough that you’d want to spend time there. Maybe it gives you an idea for something you’d like to draw, write or build yourself. There’s no reason every one of those moments needs a chest at the end of it.

If that’s the experience I’m selling, I’d be a little concerned if the only thing anybody remembered about a quest was how much it paid.

#### I want to see how ridiculous I can make this

Now take [Megabonk](https://store.steampowered.com/app/3405340/Megabonk/). You fight through hordes of enemies, pick up loot & choose from random upgrades of varying rarity. You can unlock more things to play with across runs.

Why does getting offered a better upgrade feel good?

Part of it’s fairly straightforward. Something that was giving you a hard time a minute ago is considerably easier to deal with now. That crowd you were running away from is suddenly a very convenient collection of things to kill.

But say I’ve already got an attack that hits several enemies. Now I’m offered something that has a chance to go off every time I hit one. The first thing I want to know is whether all those hits count.

That’s an example of the kind of interaction I’d try in a game like this. I’m already looking for a big group of enemies before I’ve even closed the upgrade screen.

There are a few different pleasures in there. Wondering what I’ll get offered. Recognising a good combination. Taking a chance on it. Seeing the whole screen go nuts because I was right. And occasionally finding out that the plain-looking upgrade I’d been ignoring for six runs is absolutely ridiculous under the right circumstances.

If you tell an AI to design a better reward, it can quite easily change a 10 to a 20. I’d like to know **what I’ll be able to do with the 20 that I couldn’t do with the 10**.

I can enjoy a run, lose it & be quite happy to go do something else. I don’t owe the game another evening to find out whether that combination worked. If I do stay up trying six more combinations, that was my idea.

#### How much of my evening are you asking for?

You can spend a whole weekend experimenting with builds in a game you originally picked up for a quick run. You can also spend twenty minutes finishing a contract in a much longer RPG. The amount of time I have tonight & how involved I want to get over the next few months are two different questions.

I’d separate three things when you’re designing a feature.

| | A quick run | An ongoing adventure |
| --- | --- | --- |
| What happened in the game? | I survived a wave that killed me last time. | I finished a difficult contract & decided who to believe. |
| What did I experience while I was doing it? | Panic, a little gamble on an upgrade & the satisfaction of watching it work. | Curiosity, a good fight & some fairly serious doubts about my decision. |
| What did I take away from it? | A laugh, a trick I figured out & an idea for another run. | A scene I’ll remember, an opinion about a character & a reason to go back. |

Those are possible answers. Different people can get something completely different out of the same game. Decide which answer matters enough to you that you’d change the design if nobody was getting it.

### Give the harbour two different endings

Let’s try it with our truck.

In the quick version, I’ve got one shift to clear as much cargo as I can. Halfway through I get a choice. I can double the speed of the crane or keep the freezer running while I lift. At six the truck pulls away. Show me the load I saved, what spoiled & how close I came to beating my best shift. Let me try again immediately or leave with the result settled.

In the longer version, that truck belongs to the woman who gave me my first contract. She’s been turning up at six every morning since I had one crane & a dirt road. One morning she’s standing on the wharf at five. No truck.

I’m willing to bet a few of you want to know what happened to the truck.

Now imagine introducing her for the first time at five that morning. Would you have noticed anything was wrong?

That’s a fairly important consideration when we get around to testing this. **Sometimes the part of the game you need to test happened yesterday.**

## 2. How much game can you fit in there?

There’s a version of gaming history that goes from a couple of dots on a screen to being able to count the pores on somebody’s nose. It’s a fairly accurate description of what happened to the dots. It doesn’t explain why somebody wanted another turn.

Here are a few decisions I think are considerably more useful to us. The links go to the people involved, the published code or the institution preserving the work. The harbour examples are ours.

### 1962 · Give two people the same problem

In [Spacewar!](https://www.computerhistory.org/pdp-1/spacewar/) two people controlled ships on a computer called the PDP-1. The computer worked out things like motion & gravity. The other person supplied a rather important part of the difficulty.

Think about what happens when you miss a shot in a game where your ship has momentum. You still have to deal with where you’re going. So does the other guy. A fairly small set of rules gives both of you something to learn about each other.

We could get a surprising amount of mileage out of two people sharing one crane. Before we spend time building online multiplayer, give two people a pencil each & see if they can agree on a schedule.

### The cartridge years · What would you buy with twenty bytes?

In Nintendo’s [interview with the original Super Mario Bros. developers](https://iwataasks.nintendo.com/interviews/wii/mario25th/4/2/), Toshihiko Nakago remembers looking for little bits of free space. He explains what finding another twenty bytes could mean in terms of additional blocks they could place.

I love that way of looking at it. If I tell you I saved twenty bytes, you probably don’t care. If I show you the jump I can build with the extra blocks, you might.

When you get some performance back, decide what it’s worth. Sometimes I’d spend it on a longer sightline. Sometimes I’d keep it so the game still runs properly when two things go wrong at once.

### The 1990s · What can the player possibly see?

In the [released Doom renderer](https://github.com/id-Software/DOOM/blob/master/linuxdoom-1.10/r_bsp.c), look for `R_RenderBSPNode`. The map is divided into smaller regions using a tree of dividing lines, a technique called binary space partitioning (BSP). The renderer visits the side the viewer’s on first. Before going down the other branch it checks whether that region’s enclosing box could still contribute to the view.

There’s a reason the order matters. Once you know which parts of the view a solid wall has already covered, you may be able to rule out a whole group of things behind it. You’ve saved yourself the work of asking about each one individually.

[Andy Gavin describes another answer](https://all-things-andy-gavin.com/2011/02/04/making-crash-bandicoot-part-3/) when they were making Crash Bandicoot. They experimented with the camera & settled on branching tracks. Knowing where the camera could go let them work out a lot of the visibility & drawing order on their workstations ahead of time. The PlayStation had about two megabytes of main memory. Gavin describes building levels several times that size.

They paid for it in tools, preparation time & restrictions on where you could look. That’s an important part of the story.

Imagine we’re six months into making our harbour & I casually ask if we can let the player get out of the crane and walk around anywhere. What did we build on the assumption that you’d always be looking down? Are there backs on the warehouses? Does the shoreline look any good from a metre away? Can you walk under the crane while it’s carrying a load?

That little camera request could change the cost of every building we’ve made.

### The 2000s · Sometimes the game needs to leave you alone

In [Michael Booth’s 2009 talk on Left 4 Dead](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf), the team describes estimating how much pressure the survivors are under & using that information to vary when threats arrive.

Think of the difference between a storm every three minutes & a storm that gives you just enough time to look at the mess from the last one and say, “I know how I’d fix that.”

If our player never gets a chance to reroute the trucks, we’ve made a game about responding to emergencies. I wanted a game about designing a better yard. I might need a perfectly uneventful Tuesday morning.

### The 2010s · One developer & a very long conveyor

Two separate stories are worth putting beside each other.

[Eric Barone made the original release of Stardew Valley solo](https://www.stardewvalley.net/faq/). It took four and a half years. Later updates involved other people. If you take the first sentence as encouragement, keep the second one in your production plan.

In 2017, [Factorio’s developers explained a change to their conveyors](https://www.factorio.com/blog/post/fff-176). Picture twenty boxes moving at the same speed. How much did the distance between box seven & box eight change in the last second?

It didn’t.

On an uninterrupted stretch they could often get away with changing the gaps at the ends. When the line backed up, they had to deal with the gaps closing inside it. Looking up an arbitrary item’s position also became less convenient. They knew which question their game asked most often & made that one cheap.

### Now give that developer an AI assistant

I can ask for five variations of a warehouse in the time it takes me to make coffee. I can also end up with five different door widths, none of which fit the truck.

I’d start by giving the assistant the width of the truck, the path it takes when it turns & the clearance the player needs to see it. Then I’d ask it to find the tightest turn in our existing layout and build a check that tells me when I’ve blocked it.

That’s a job I’d be happy to stop doing by hand for the next forty buildings.

## 3. Six games on the same wharf

Keep the boat, the steel, the fish & the six o’clock truck. Change what you let the player control.

| Game | What I’m thinking while I play | What has to feel right | First expensive mistake I’d test |
| --- | --- | --- | --- |
| Management | Can I clear the dock before six? | Plans, queues & understandable delays | A hundred trucks all choosing another route at once |
| First-person simulator | Can I land this load without swinging it into the cab? | Weight, depth, controls & sound | Cable contacts under load at a low frame rate |
| Turn-based tactics | Can I hold this pier for two more turns? | Movement previews, cover & a fair enemy response | Recalculating every possible move for every square |
| Survival horror | What just knocked on the freezer door? | What I can hear, what I can see & whether I dare look | A pause the first time the door opens, giving away the scare |
| Cooperative action | Can you cover me while I restart the generator? | Responsive hits & agreement about who did what | Both players using the same switch over a poor connection |
| Puzzle | In what order can I unload these crates without trapping the red one? | Clear rules & a trustworthy undo | Restoring the picture while leaving a hidden switch in the wrong state |

Now change the art. Try a hand-painted overhead view, a chunky three-dimensional model viewed at an angle & a detailed first-person scene. In each one, put a dark truck under a dark crane in the rain.

Can you tell if it’s carrying anything?

A well-placed strip of colour on a loaded truck might do more for our game than a beautifully modelled interior. In the simulator, the mirror inside that cab might be the only way you can see the hook. I’d spend the time on it.

I’d make one ugly weather scene at the closest & furthest camera positions before approving a whole set of assets. Try it at the smallest supported display size, with the sound off, then with colour alone taken out of the equation. Give the load a shape or marker you can still read. Check the same scene in motion. A screenshot won’t tell you if the cables flicker or if the lettering swims when you pan.

The [genre catalogue](Genres/README.md) is useful for finding games that solve similar problems. The [style guide](Styles/README.md) helps you decide how to show the answer. You can borrow a question from a completely different genre. A tactics game’s movement preview might be exactly what you need to show where a truck’s about to get stuck.

## 4. Who owns the fish?

Let’s get a little more technical.

The crane picks up a crate. Halfway to the truck you save the game, go to bed & load it the next day.

Where’s the fish?

If your answer is “hanging from the crane,” we’re in agreement. Where does the game think it is?

The boat might still have it listed in its inventory. The crane might have a model of it attached to the hook. The truck might already have it listed as incoming. If three different people, or three different AI sessions, wrote those features independently, it would be fairly easy for two of them to save a perfectly reasonable copy of the same fish.

Now you own twice as much fish as you went to bed with.

### Follow one crate all the way through

Give this load a number, 47. Use the inventory system we already have if there is one. We’ll give it one official record of where 47 is. Developers call the system that gets the final say the **authority**.

| Event | Where 47 is | What else is allowed to happen |
| --- | --- | --- |
| Request pickup | Boat | Reserve space on the truck. A second crane can see the reservation. |
| Hook takes the weight | Crane | Remove the load from the boat in the same operation. Start the swing & play the cable sound. |
| Truck leaves early | Crane | Release the reservation. Offer another destination. The fish still warms up. |
| Set down on the wharf | Wharf | Show the new location, update the available jobs & save the change. |
| Load an earlier save | Wherever that save recorded it | Rebuild the picture & any valid reservation from the saved state. Don’t award a delivery. |

A reservation is a promise about empty space. If I book a seat on a flight, I’m still sitting in my kitchen.

We also need to know how warm the fish is, what job the crane was doing, where it was in that job & what time it was when we saved. Otherwise our official cargo count can be perfect & loading the game still gives us free refrigeration.

You can work through most of a game’s moving parts like this. The player gives an instruction. The rules decide if it’s possible. Something changes. Art, animation, sound & the interface help the player understand what changed. Saving makes sure the answer’s still true tomorrow. In an online game the server may have to settle an argument about who got there first.

Ask the assistant to trace that journey through your actual project. If it draws a beautiful diagram & can’t point to where the boat gives up the fish, you’ve found your next job.

## 5. What I’d actually ask the AI to do

I can understand why you’d ask an assistant to “make me an inventory system.” If there’s nothing in the project yet, that may even get you something useful.

Ask for a warehouse next. Then ask for a shop, a crane & a truck. By Friday you may have four different ways to answer the question “how many do I own?”

Here’s how I’d work through it with one assistant. These are separate conversations you can have in the same session. Give it access to the relevant project files, the engine version & your current decisions. If it can’t inspect something, have it say so.

**First I want it to find out what we have.**

> Read the project instructions, inventory, transfers, save format & current tests. Follow one item from pickup to delivery. Show me the files and functions that change ownership. Which parts are only in the design notes? Where would a second crane get the chance to take the same item? Leave the files alone for now.

**Then I’d let it try to break my idea.**

> We need a save halfway through a lift. The truck can leave. Two cranes can request the same crate. Give me the shortest sequence that could lose or duplicate it. What existing operation could prevent that? If the save format needs to change, show how we’d load an old save.

**Now give it one complete job.**

> Extend the existing transfer path to handle a lift, a cancelled destination & a set-down. Keep one owner for each load. Make a failed request explain why. Connect the crane controls, visible load & save path. Reuse the current test setup. Run the two-crane case, reload mid-lift & check that repeating the delivery request pays once. Report exactly what ran, what didn’t & where I can see it.

**Finally I’d give it the evidence & ask a different question.**

> Here’s the capture from the busy dock. Find the first slow frame after the truck leaves. Compare it with an ordinary departure. Which work increased, what was waiting on it & what one change would tell us if your explanation is wrong? Keep both boats, the same camera and the same delivery rules.

If the assistant says there’s a new function called `CompleteLift`, ask what calls it. If the only answer is the test, you can have a successful test & a crane that sits there all day.

I’d keep the decisions, a small repeatable save, the test instructions & the last result with the game. Give the next session those four things. It shouldn’t have to work out which of twelve half-finished conversations you eventually agreed with.

On a small project the [Overseer](Overseer-AI.md) can be a responsibility you take on yourself. One person decides what belongs in the game. One change at a time goes into a shared map. Someone checks whether the final thing actually works. You can use more assistants when there are independent jobs. Two people editing the same crane at once sounds remarkably similar to the problem we just had with the fish.

### Use it for the bits between jobs

Say the artist has given us a lovely picture of the crane & the programmer has made a hook that moves between two points. Both of those jobs look finished. Then we put the hook on the crane & it passes straight through the cab.

This is where I’d put the assistant to work again. Give it the actual dimensions, pivot points, permitted angles & the path of the load. Have it draw the reach of the arm from above, flag any pickup point it can’t reach & add a test for the widest load. If all it has is the picture, any dimensions it suggests are estimates. Verify them against the model.

I’d do the same thing with the sound. Give it the list of events the crane actually produces. Ask it which sound should stop if I cancel a job halfway through. A looping motor can carry on for the rest of the evening because everybody remembered to start it & the one place we stop it is at the end of a successful lift.

Keep a little record of where the art, music, voices, code & other assets came from, including anything you generated. Record the tool, source material, licence or permission, edits & intended use. Keep private project files out of services you haven’t approved for them. An assistant can help find gaps in that list. It can’t give you permission on somebody else’s behalf.

## 6. The first playable night

Let’s build enough of this game to make a bad decision & live with it.

Start at 5:50 with zero accumulated warming. The truck leaves at 6:00 sharp. Moving the steel takes three minutes. Loading the fish takes four. The steel has to move first. With the freezer off, the fish can take six minutes of warming. At **more than six** it spoils. For this exercise the powered freezer removes one minute of accumulated warming per minute, down to zero. The game clock stops when paused. These are made-up game rules.

Assume the fish stays in cold storage until its lift begins. The crane uses all the available power while moving. The freezer can run between lifts. Once the final lift starts the load is out in the open.

Run it on paper.

- **5:50 to 5:53.** Move the steel. We’ve accumulated three minutes of warming.
- **5:53 to 5:57.** Load the fish immediately. Seven minutes. We’re early & the load’s spoiled.
- **Try again.** At 5:53 switch the freezer back on for two minutes. We’ve brought the warming down to one. Load from 5:55 to 5:59. Five minutes of warming. We make it.

Could I get away with one minute of cooling? Yes. That’s why I bothered to specify *more than* six. Somewhere along the line a programmer is going to have to choose between `>` & `>=`. You just designed a test for them.

Now we’ve got another problem. Once I know the answer, why would I play tomorrow?

Let me spend the money I earned moving the steel rack out of the loading lane. Tomorrow I can start on the fish immediately. The next boat brings more steel than the new rack holds. Do I buy more space, change the unloading order or spend the money on a second power supply?

That’s the **gameplay loop**. I make a plan, watch it run, understand where it fell apart & use what I earned or learned to try something better. If buying the rack simply unlocks the same problem with a larger number on it, I’d probably get bored of it fairly quickly.

### Put it in Unreal Engine 5

I’d use a small map, a camera at the intended playing distance & simple shapes the right size. Give each load a clear destination. Let me select the crane, issue a job, see when it’ll finish, cancel a pending job & tell why an order was refused. Build the clock and transfer rules where the project already handles simulation. Have the visible crane follow the job’s progress.

Make the freezer hum stop when the crane starts. Put a temperature trend beside the load. Leave a mark on the schedule showing when the truck’s going. Let me pause & inspect it. Now try the bad run again. Did you know you were in trouble before the game told you what you lost?

Build a complete trip through the game. Start a shift, play it, settle the bill, buy the rack, save, quit & come back to the improved yard. Use a packaged build, the version you can run outside the editor. Try it with the actual controls you expect people to use.

### Play the thing before you build the rest of it

I’d like you to do something once that first load gets across the wharf.

Play it again.

You already know the answer. You’ve seen the animation. There’s nothing left to unlock in this version. Is there anything you feel like trying?

Maybe you want to see how late you can start the lift. Maybe you’ve figured out a better spot for the rack. Maybe you’re sitting there thinking, “Well, that works,” & you’re considerably more interested in opening the editor than playing another shift.

I’d pay attention to that last one. Getting something you’ve been fighting with all afternoon to finally work is a very satisfying experience. Your player didn’t spend the afternoon fixing it. What’s left for them?

Try changing one thing. Give them enough money to move the rack **or** buy backup power. Run the next shift with their choice. Does it change what they pay attention to? If everybody buys the same thing, try a shipment where the other option has a real advantage. If they understand both choices & still don’t particularly care, I’d hold off on making another thirty upgrades.

### Does the crane feel heavy or does it feel broken?

Press the button. Half a second later the crane starts moving.

Now try it again with exactly the same delay. This time the instant you press the button the brake releases with a clunk, the cable pulls tight & the motor starts taking the weight. Half a second later the crate leaves the ground.

Same lift time. Considerably different information coming back through your eyes & ears.

Build both versions with the same controls, camera, load & deadline. Watch for somebody pressing the button twice, looking down at the controller or cancelling an order they didn’t realise was already underway. Ask them when they knew the crane had accepted the job. Try it with the sound off. If the cable’s too small to see from the normal camera, we’ve still got work to do.

That’s **game feel**. What happens between you doing something & the game convincing you it understood what you meant? How much control do you feel you have over what happens next?

For a sword swing I’d try hitting, missing & changing my mind halfway through. For a truck I’d try stopping exactly where I want the rear wheels. For the harbour manager I’d try changing a bad order before it costs me a shipment. You can learn a lot about a control by deliberately screwing up & trying to recover.

### How small can the test be?

A **feature test** can be one crane, one crate & a restart button. Find out if you can place the load where you intended and whether doing it feels right.

A **playable loop** needs enough around that crane to give you a reason to care where the crate lands. Play a shift, get the result, make a change & see what it does to the next shift.

A **vertical slice** takes a small but representative piece of the game through to the quality you intend to ship. For this harbour I’d take one working stretch of wharf through an arrival, an interruption, a decision, a delivery & the start of the next shift. Put in the actual controls, sound, lighting, readable warnings, saving & consequences. Run it on the hardware you intend to support. Then find out how much work it takes to make another delivery using those same tools.

You can do all three with one developer & an AI assistant. Have it set up a repeatable starting position, a quick reset & a way to switch between two versions of the thing you’re unsure about. Play them yourself. Then give the controls to somebody who doesn’t already know how it’s supposed to work.

Be careful what you leave out. Grey boxes are fine for finding out if I can line up a truck. If the appeal of the game is walking out onto a foggy wharf at five in the morning, recognising somebody who shouldn’t be there & wondering what’s happened, I’m going to need a pretty good version of that morning.

And if you want to know what happens when both ships arrive in the rain, fill the rest of the port with representative loads & [measure it](Technical/Optimization/README.md). The quiet morning & the busiest minute of the day are both useful tests.

## 7. How many crates are there?

A hundred thousand.

That sounds like a lot. What are they doing?

If I have a hundred thousand identical nails in a bin & you buy ten, I can subtract ten. If I tip that bin over, you want to watch the nails bounce down a staircase & then you want to pick out the one you scratched your name into, you’ve asked me to build something considerably more complicated.

Here are five different answers for the same hypothetical port.

| Question | Count |
| --- | ---: |
| How many crates do we have to remember? | 100,000 |
| How many have their detailed records in the current area? | 4,000 |
| How many can I see from here? | 600 |
| How many are being moved? | 12 |
| How many have just changed hands? | 2 |

Those groups can overlap. The two that changed hands might be on the other side of the map.

If we give every crate its own little program that checks sixty times a second whether somebody’s picked it up, that’s six million checks a second. The crane already knows when it picks one up. Can it tell the inventory at that point?

I don’t need to know how many millionths of a second the check takes to ask that question. I do need to measure it before I tell you how much faster the game runs.

### The optimization that costs you a boatload of fish

Take a different shipment that stays inside the freezer. We decide to save some work by calculating what happened to it when you return to the dock. You were gone for seven minutes & it’s running when you get back. We give you seven minutes of cooling.

Except the crane was using the power for the first six.

Try it with two minutes of warming already on the clock. Five minutes into the job the fish spoiled. Turning the freezer back on can’t undo that. Our “optimized” version has just made it profitable to leave the dock whenever you’re about to ruin a load.

We can still skip the uneventful time. Keep the times at which power changes, calculate what happened between them & make sure we catch the point where the load spoiled. If something else has to act at that exact moment, schedule that event too. The [worked simulation example](Technical/Optimization/Simulation.md) goes through the arithmetic & the failure cases.

That’s what I mean by thinking about optimization from the beginning. Decide what you have to remember & what can change the answer. You can wait for a measurement before you spend a week making the arithmetic faster.

### Where did the time go?

At sixty frames per second, we get roughly 16.67 milliseconds to deliver the next frame. A millisecond is a thousandth of a second. If a ship arrives & one frame takes 120 milliseconds, the player may feel the controls stick exactly when they need them.

Maybe the computer’s finding new routes for all the trucks. Maybe the graphics card’s busy drawing layers of spray over the whole screen. Maybe the game’s waiting for the sound of the ship’s horn to load.

Turning the water quality down for all three because the problem happens near a boat would be a bit of a guess.

Record what the engine was doing. Compare a normal arrival with the bad one. Change one thing that should make a difference if your explanation is right & run it again. If the result surprises you, good. That was a lot cheaper than rewriting the water.

The [optimization handbook](Technical/Optimization/README.md) walks through that process, including what to ask the AI to look for & how to tell when it’s fixed the wrong thing.

## 8. Watch what they blame

Imagine you get somebody to try the first shift. They miss the truck & tell you the crane is too slow.

You know for a fact they had time. You just worked it out on paper.

I’d be very interested in what they did between 5:53 and 5:55.

If they spent two minutes trying to select the freezer through the roof of a warehouse, we have a camera or selection problem. If they were watching a temperature gauge that only updates when the mouse is over it, we have an information problem. If they knew exactly what to do & had to sit there staring at the clock, maybe the crane really is too slow.

I’d ask them what they thought was going to happen when they pressed the button. Then I’d shut up long enough to hear the answer.

Keep three lines in the playtest notes. What you saw, what the player said & what you think caused it. Give those to the AI separately. Ask it for a test that would distinguish your explanation from another reasonable one.

For example, let the player select the freezer from the power panel without changing the time it takes to move anything. Watch another first-time player. If they still miss the truck, see where the time went this time.

And if they find a completely different solution, give it a minute before you fix it. Moving the truck instead of the steel might be the first genuinely interesting thing somebody does with your game.

### “Was it fun?”

I’d still ask. I’d just like to know which part they’re talking about.

Imagine somebody tells you they loved the game & immediately starts another shift. That sounds fairly promising. Then you find out they thought they’d lose their pay if they quit before the next morning.

I’d fix that misunderstanding & see what they do once they know they can leave.

For a short game, let the shift end. Give them the result, make it obvious what they’ve kept & give them an equally clear way to play again or quit. Ask what went through their head when the truck left. If they say, “I finally got the whole load out with three seconds to spare,” that’s a pretty good evening’s entertainment for somebody who had ten minutes to kill.

For the longer game I’d like to see what happens when they come back.

Remember the woman who showed up without her truck? For this version I’d change the first few deliveries so the player gets to work with her. Give her a reason to be memorable. On the first morning, when you’re about to ruin your first shipment, she backs the truck right up beside the freezer & saves you a lift. On the next one, let the player decide whether to leave that space open for her or put the new rack there.

Let them save & come back another day. Put her on the wharf at five. Leave the camera alone. Don’t stick a big yellow arrow over her head. See what they do.

Maybe they go straight over to ask her what happened. Maybe they open the delivery schedule to see if the truck’s late. Maybe they’re just happy to have a free parking space.

Those are three fairly different reactions. If they check the schedule, I’d ask what they were looking for before I wrote down that they cared about her. They may be worried about the fish.

**Somebody noticing a change, understanding it & caring about it are three separate things.**

If they never saw her, look at how you framed the scene. If they saw her & thought she was just another worker, take another look at the earlier deliveries. If they knew exactly who she was & wanted to get back to organising the yard, you might have found out what they actually bought your game for.

I’d rather learn that after writing one character than after paying to have forty of them voiced.

There’s a [playtest sheet](Production/Playtesting.md) you can use for either version. Hand the AI the observations & ask it to find other explanations you may have missed. Keep the player’s actual words beside them. It’s remarkably easy to turn “I saw her” into “the player was emotionally invested in the story” by the third summary.

## 9. The second harbour

Before I make another port, I want to know how long it takes me to make one more **working** delivery.

That includes writing the job, making the load identifiable, placing it, getting the crane to pick it up, pricing it, handling a failed delivery, saving it, explaining it to the player & checking an old save. Time the entire trip through your tools.

Suppose the assistant writes thirty contracts in ten minutes & it takes you forty minutes each to check the routes, rewards and failure cases. You’ve just given yourself twenty hours of checking. I’d put some of that time into a tool that flags impossible deadlines, duplicate rewards & loads that won’t fit through a gate.

Start the second port by changing one assumption. Maybe the tide shuts the lower wharf for part of the day. Can we use the same scheduling rules we used for the truck? Can the player see the tide coming? Is the solution different enough to justify building the place?

We can reuse the warehouse pieces, crane controls, cargo rules & save format while giving someone a different problem to solve.

Put the actual decisions into a short [game design document](Production/GDD_and_Scope.md). Include one ordinary shift, one awful shift, the things you refuse to lose & what you’re willing to simplify. Give the [technical plan](Technical/PerformancePlanning.md) the same shifts. It’s surprisingly easy to price out an empty harbour while the artist is drawing a full one.

## 10. The save you didn’t make

The most useful save in the project might belong to the person who built that ridiculous shipping yard in the first place.

With their permission, strip out personal information & keep a version you can test. Write down the build, camera position, time, weather & what they did to bring the second boat in. Keep a copy from before your fix. Load it again when you change navigation, lighting, inventory or the way the world loads.

Before release, install the game somewhere clean. Play the first shift without the editor. Remap a control. Turn the sound down. Try the lowest supported settings. Fill the yard. Quit halfway through a lift. Update the game & load yesterday’s save. Check that the hook still has the fish, the truck’s still booked & the money hasn’t been paid twice.

Go through the [release checks](Production/Release_Checklist.md) for the platforms you’re actually shipping on. Keep the previous working build & a safe copy of the save before any conversion. If you have to roll back an update, find out in advance whether the older game can read the newer save. A replacement executable won’t put somebody’s three evenings back.

Then sit down & play long enough to afford the second boat.

When it pulls in, I want you looking at that truck.

Did it get through?

---

[Player experience references](Production/REFERENCES.md#player-experience-and-playtesting) · [Technical walkthroughs](Technical/Optimization/README.md) · [Historical sources & engine references](Technical/Optimization/References.md) · [Game systems](Systems/README.md) · [Production & shipping](Production/README.md) · [Back to the library](README.md)
