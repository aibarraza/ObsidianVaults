### Overview of FLA and FLQA
FLA and FLQA can be the same person, representing the frontline agent and the frontline qualifying agent, respectively. FLA refers to the frontline agent, directly sponsored individuals, creating an immediate connection between the sponsor and the sponsee. FLQA signifies a qualified frontline agent and their ability to qualify for certain criteria, such as reaching a minimum gross commission income (GCI) threshold within a rolling six-month period.
### Qualification Criteria for FLA and FLQA
The qualification criteria differ between FLA and FLQA based on the ability to meet the GCI requirement. FLA represents the frontline agent, while FLQA, with the addition of 'Q', represents the qualified frontline agent. To transition from FLA to FLQA, an agent must meet the minimum GCI threshold, usually set at $5,000 within a rolling six-month period in regions like the U.S., Canada, Puerto Rico, and other USD currency-based countries. GCI stands for gross commission income and represents the earnings before deducting fees and expenses. The key distinction lies in the qualification process, where agents must attain the specified GCI threshold to become qualified as FLQA.
##### Other Key Points:
-  FLA refers to the frontline agents who directly sponsor others, while FLQA is the qualified version of FLA.
-  The main difference between FLA and FLQA is the qualification status, with FLQA agents meeting specific criteria to qualify.
-  GCI (Gross Commission Income) plays a vital role in determining qualification, with a minimum threshold required for eligibility.

---

## First of the Month Refresh Process
The first of the month refresh process in IRSS involves two scripts that run in a specific order. Sponsees refresh first, then sponsers refresh. The order is crucial to ensure that sponsees are updated before sponsors to avoid missing important updates. If a sponsee refreshes before the sponsor, they will be marked as qualified, and the sponsor will see the updated status during their refresh. This process occurs at zero UTC on the first of every month and is executed by Prod Support. Midmonth refreshes simulate the first of the month process but do not include both sponsor and sponsee refreshes. Factors like sponsor changes, new recruits, and new age and grace period triggers can initiate midmonth refreshes, creating new eligibility statuses and history lines for agents.


**Midmonth Refresh Events:**
Midmonth refresh events in IRSS are triggered by specific events that differ from the first of the month refresh process. These events include sponsor changes, new recruits becoming active or inactive, and new age and grace period triggers. Each event leads to a refresh, clearing the benchmark cache and creating a new eligibility status history line for the agent. The midmonth refreshes are documented with detailed reasons for the refresh, such as sponsor updates, new age and grace period triggers, or new agent additions. These events occur outside the scheduled first of the month refresh and have implications on agent statuses and eligibility.


**New Agent Grace Period:**
The new agent grace period in IRSS guarantees six months of eligibility to agents who qualify for the first time as FLQAs. This grace period is unique to the initial qualification and ensures agents' eligibility for six months regardless of subsequent qualifications. During the new agent grace period, agents immediately refresh upon qualification, and both the agent and their sponsor undergo a refresh event. Unlike regular qualifications, the new agent grace period results in an immediate refresh, marking the agent as FLQA for six months. After the grace period expires, the agent falls in line with the rolling six-month qualification periods and the standard first of the month refresh cycles.


### Other Key Points:
-  The first of the month refresh process is a critical system update that refreshes agent statuses and benchmarks.
-  Sponsees refresh first, followed by sponsers, to ensure accurate qualification and alignment within the system.
-  The order of refresh is crucial to prevent discrepancies in agent qualification status.


---

## Qualifying Transactions
Qualifying transactions are determined based on specific criteria such as personal sales, listing sales, referrals, and lease rentals. Each transaction is evaluated to determine if it qualifies for FLQA. Here is a breakdown of the discussed scenarios:

1. Sale Type Transaction with 4,000 GCI: Qualifying. The transaction is qualifying because it is not a personal sale and does not fall under the category of another type file with GCI lower than 1,000.

2. Lease Rental with 7,500 GCI and a Personal Sale: Not qualifying. The lease rental does not qualify due to being a personal sale.

3. Listing and Sale with 850 GCI: Qualifying. Both listing and sale transactions qualify as they are not personal sales or another type file.

4. Referral with 999 GCI: Not qualifying. The referral does not qualify due to being categorized as another type file with less than 1,000 GCI.

5. Listing with 1,000 GCI: Qualifying.

6. BPO with 1,000 GCI: Qualifying.

7. Sale with 150 GCI: Qualifying.

8. Lease with 2,000 GCI: Qualifying.

9. Listing and Sale with 7,000 GCI Personal Sale: Not qualifying. The transaction is not qualifying because it involves a personal sale.

10. Sale Type with 250 GCI: Qualifying.

11. Sale Type with 4,000 GCI: Not qualifying. The transaction does not qualify for FLQA due to not meeting the minimum 5,000 GCI requirement.

12. Lease Rental with 7,500 GCI: Not qualifying. The transaction does not qualify due to being a personal sale.

13. Both Listing and Sale with 850 GCI: Not qualifying. The transactions do not qualify because they fall under separate months based on close dates.

14. Sale Type with 5,000 GCI: Not qualifying. The transaction falls under a different month based on the close date, requiring a refresh on 4/1 for qualification.


### Other Key Points:
- 📍 Qualifying transactions are categorized based on factors like personal sales, listing sales, referrals, and lease rentals.
- 📍 Personal sales and other specific file types impact qualification status, with GCI thresholds influencing eligibility.
- 📍 Understanding the nuances of various transaction types is crucial to accurately determine qualification status.


---
# Transcribe

All right lose my brain share my screen here we go all right so one thing i wanted to do today is i wanted to do um thats the wrong direction i wanted to do an overview um mainly to make sure that we go back over the stuff that we talked about you know a little bit less than a week ago um i know youve had a lot of information thrown at you so i think this. 

This would be a really handy glossary. And again, i know youve looked at a lot of stuff. So today we are really just gonna stick with the fla, the flqa, the qualifying transactions, and then tying the qualifying transactions into is the agent qualified? Theres a whole nother side of revenue share regarding payouts, but were gonna talk about that later. I wanna really solidify this side of irss first. So, you know,. 

Overview, and again, feel free to interrupt me at any time, ask any questions. Overview, fla, again, is the frontline agent. That really just means anybody whos directly sponsored. So again, if you sponsor me, then im your fla. If i sponsor rosetta, rosetta is not your fla because theres not a direct connection between you and her. Im in the middle. So again,. 

Fla is just anybody whos in that front line, level one, immediate connection between sponsor, sponsee. The qualifying side of this, i know i said this last week, between fla and flqa, the only difference is the q. They are the same person. Still me. I will always be an fla for you. But i might not always be qualified, meaning that i go from being just an f. 

To also being an flqa. Again, frontline qualifying agent, the only difference is the queue. Thats it, same person. We use. From transactions, no matter where it comes from, being trx for us and canada, or lightweight trxs, whether thats uk, australia, or global, which is a lot of the global countries, we use a field called gci, scams for gross committment. 

Commission income. Its the gross income that that agent would be earning before their fees to exp. Again, i know we talked about last week that every country is a little bit different from the qa perspective. Obviously, i defer to how cynthia and rosetta and everyone does it. I personally dont memorize them. I use the configurations or confluence page if i needed to reference how much, you know, mexicos uh requirements for for example. 

I dont know off the top of my head. I do know, however, u.s. and canada, places like puerto rico, anywhere that uses usd currency is going to have 5,000. So the biggest thing about fla and flqa is how they qualify and how, you know, just the climate. It could have been, you know, just having shots of like the one. Thats it. Any of the three was good. 

To me about not knowing too much about governor walsh but said that here in detroit they do know and from what theyve heard hes a strong supporter of the union so that just gives you a sense of the messaging that has already been out there and the impact that this picket have not just on states that he represents state he represents minnesota and neighboring state of wisconsin long theyre qualified and how they come on, meaning when do they start. 

The biggest thing that i always find that people get tripped up on is to qualify they have to reach that minimum gci so again well just keep it simple that five thousand dollars within that rolling six months period we say rolling because not every agent and every scenario is guaranteed six months. The only way to guarantee yourself six months is to have five. 

Or more because obviously we look back every six months as long as you have that 5,000 you remain qualified but if an agent has multiple files that span, you know, weeks or even sometimes months that make up that five,000, lets just say they had a file in january, february, and march, and the march file met that five,000 for them, then we would use the march file to determine. 

They expire but keep in mind since its rolling we require all of those other two files to keep them qualified so the easiest way im not sure how much in qa you guys would use like the expiration um being that irsf determines it for you um but the best way to look at it is every first of the month we look back six months. 

Every first, we look back six months. Is the file in that period? If the answer is no, then we dont count it. The answer is yes, we look at it. That to me, when i was learning, was the simplest way to look at it. Again, in support, which is where i spent the last three years, we did a lot of different analysis where we had to make sure that the actual close dates were accurate. Same philosophy applies. If its three files, you obviously arent going,. 

Going to come on flqa until that third transaction were using the same example january february and march but since that january file is required for them to be an flqa we use that january file but keep in mind that as the months progress and january falls off theyre no longer going to be qualified because february and march dont provide them enough gc. 

So, for agents, it can be a little confusing if theyre trying to look at it themselves, mainly just because sometimes agents have a lot of files. From an application perspective, irss does do the calculations for you within the application, youll see the expiration date, but from an overall program perspective, just to you know reiterate that it is rolling so every first we look back this piece right here. 

Here is usually what trips a lot of people up because they just automatically assume once they hit the five,000, theyre qualified for six months, no matter if transactions are within those six month range or not. And thats not the case. Um, not always in the, in the typical, well get to a caveat of that here in a bit, but how do we determine that expiration date? The thing we were just talking about. So we talked about this last week. 

Have a few dates, one being an actual close date, another being a paid date, and another being a settlement date. Irss does not do any calculations until a file settles. So the settlement date is when we would, as an app, consume and calculate. But we use the actual close date to determine the calculations. That is awesome. 

Honestly something that used to trip me up a lot when i was learning years ago because i just assumed that it was one date and so sometimes trying to divide the two is difficult but the only thing we use the settlement date for is to simply say thats when irss consumed it to do something the actual close date is what is always used no matter what were talking about whether its flqa or paying out or anything the actual close date is what we use to determine what we do that is. 

That is crucial. The last thing that we talked about last week that we didnt go too, too much into, so i have these two tabs, i saw that you were in them, to kind of really hone this today is qualifying transactions. You know, its great to know that flqa means that they qualified, but how do they qualify? What does that actually mean? So. I always find it in the way that ive always taught it or documented it is its easier to tell you its not a qualifying transaction. 

So qualifying transactions, and keep in mind, you know, were talking u.s. minimums here, is not a personal sale. So in trx, i dont know if global has this yet or not, but the same would apply over there when and if they ever had this. They have the ability to mark a transaction personal sale. So obviously the real estate agent who resides in our brokerage is the person whos either buying or selling the home themselves personally, like on the documents. So they flag it up. 

Which means they dont pay fees to exp. Or if they pay anything, its very nominal. Because of that, we automatically dont qualify these files because they dont pay company dollar. So it doesnt matter if theres gci. It doesnt matter if its a qualifying amount of gci. If its a personal sale, it does not qualify. The other side to this is other type files. Youre going to hear that quite a bit in your duration here with exp. It just means lease rentals, bpos, or referrals. 

Of the grouping of other type files so if a other type file has a gci lower than a thousand dollars now keep in mind this is also configurable this would also reside within your irss configurations im gonna be honest again i dont memorize these because its all currency conversions to the countries and its just not something i hold in my brain um but for the u.s. its a thousand dollars. So if an other type file is less than a thousand with the gci,. 

You dont qualify it. 999, not qualified. 1,000, qualified. So when a transaction comes in and were determining as to whether or not that gci should count towards the flqa qualifications for this agent, we look at these two things. Is it a personal sale? Yes. Does it qualify? No. Is it another type file? If it is, is the gci greater than one,000 or equal to or greater than one,000? If the answer is yes,. 

Pool qualified? The answer is no. And so its 999 or less. We mark it not qualified. This here, this is honestly, a lot of it is just memorization. These docs that i sent you, as well as any kind of documentation that maybe cynthia had or anyone else had that has this information, use it. Because im going to be so honest, when i was first learning revshare, and i honestly support our qa, both sides are researching. 

And making sure something worked as it should, whether its an agent bringing it or a developer finishing a card. Reference them. I had a huge notebook that i referenced because a lot of this documentation didnt exist back when i was learning. I used a notebook and i referenced it for probably about six months. And eventually i just stopped looking at it because i had just solidified the knowledge. So, you know, all of this stuff that were building out is for you to keep. 

Any of the documentation that ive already provided you is there to reference as often as you need. So i would just, i would lean on these until you just feel like, you look back and youre like, wow, i havent looked at that document in two months. Crazy. I guess i just dont need it anymore. But its there if you ever need to reference it. I want to talk about a few new things that we didnt address last week and then move on to kind of some of these questions and answers. Do you have any questions going over this topic? 

Top part, kind of that review from last week. Yeah. I have a confusion in gci. Basically, gci is the agents commission. Correct! And i can show it to you on a file. That might make it easier for you two to kind of put it all together. Lets see how hes gonna have files. Okay, so in a transaction on the commission fee breakdown, now this is trx. 

Obviously is an irss um youre gonna have a cfb so this is a commission fee breakdown this, it doesnt say gci. Now, granted, in lightweight trxs, they actually do label it gci. Here is just our commission after applicable taxes. This is the gross commission income. So in this case, on the seller side, it was 565,000. 

Gross revenue. There wasnt any bonuses or concessions. There werent any mls transaction fees. There arent any outside referrals. So when we look at daniel teston being the agent whos receiving funds on the seller side, hes getting 100. His commission starts at 565. 

I wouldnt use the agent commission field to ever, if you were to look in trx, to ever do gci because if there is tax. 

Which some states do have a tax, washington, i think theres a few other ones that do, its always gonna be after applicable taxes. So i always personally look at this green bar, commission after exp coagents, this is gonna be what transfers over. So in this case, the gci for daniel on this file is 565. What this looks like in irss, and to give you a little. 

I dont know how much paleo go into trx. I dont know where, if youre going to be with us full time, if youll float. This middle section, the commission fee breakdowns are kind of broken up into three sections. The overall top part of their percentage, their overall commission, if they have any taxes. What that total is so obviously if there was a deduction here of any kind it would be this green total would be 565 minus whatever those deductions were and thats what this would be so lets just say they paid 100. 

In tax. It would be 465. This middle section is all the fees to exp. So it would start, again, mathematically at 565. Then it would say, okay, is there company commission? Are there fees? Here are the three fees. And then what are those total deductions? It would, within this section, so this section right here would be these total deductions. You would take their gci, which is what we care about, their gross income, and then we deduct. 

Deduct it from their total deductions, and then youd have their net commission. Typically, unless an agent has some weird outstanding things they have to pay, garnishments, stuff like that, or if theyre part of the agent equity program, then the net commission is usually going to be their payout. In this case, hes part of the stock program, so hes actually going to receive a payment for 384.75. Irss doesnt care about any of this stuff other than company commission, which we havent talked about yet. Other than that, these are the only. 

Two fields that irss cares about regarding values, like monetary values. When irss consumes this, log in, and lets just look at system key one. I guess we can see if this transaction is actually here. Actually, its not closed, so it wouldnt be. Lets just look at this one. So when a file comes into irss, we only store the commission fee breakdown values that we care about. So here you go. 

Us saying exp was that labeled again commission after exp coagents we label a gci this value right here would in theory it always should represent this value here when were talking about us and canadian files does that clarify that a little bit for you yes okay, perfect. And again, i dont know if you have any real estate. 

Knowledge or background coming into exp i didnt three and a half years ago so honestly a lot of this stuff like the definition of what a lot of these fields meant kind of went over my head if you have knowledge coming in thats great if you dont the best thing i can say for you is learn the definitions especially for irss learn the things that impact our calculations gci company commission and the actual close date the other stuff will come to you like as you start. 

And working through these files, a lot of it just takes time. But when it obviously comes in, we look to see if it has igci. And if it does, see here, eligible for production benchmark status. Production benchmark equals slqa. That irss just calls it the production benchmark. Youre never gonna really hear this spoken anywhere outside of like a development team. Because its not what the agentfacing world knows. 

If you were to tell an agent, oh, yeah, your production benchmark status is qualified, theyre going to ask you what in the world youre talking about. It means flqa. So in this case, it was a lease rental, but it had over one,000, so we marked it eligible. And then we went on our merry little way doing all of our other stuff. To talk about some new things that we didnt talk about last month or last week in too much detail is first of the month. 

So irss has two processes. I think we might have touched on this a little bit, and i promise you it will be said very, very often. First of the month, fotm is probably what youre going to see in chat. It runs every first to refresh all agents within irss, and it is two scripts. And they run in a very particular order. The sponsors refresh first, the sponsors refresh second. I think they built. 

Based off of, like, agent ids or uuids to make sure that the order would work. Definitely not a developer, so i would defer to keith if you needed to ever learn more of the specifics of that script. But the high level is that the sponsor always has to refresh. Or, im sorry. Sponsors refresh first, as i screw this up. Sponsors second. Mainly because if you have a situation where you youre my sponsor and im your sponsee, if you. 

Refresh before me, youre not going to pick up anything within my refresh. So lets just say im going to qualify for flqa on february 1st. Its now february 1st and something happens where you refresh before me. So when you refresh to look at all of your frontline agents to say, okay, whos qualified? Whos going to come on for me? And i havent updated yet. Im not going to look as if im qualified. 

But if i refresh before you, im now going to flip to qualified. Im going to get that queue. And then when you refresh, youre going to see the systems going to see, oh, victoria is now qualified. Mark her an flqa for her sponsor. So theres a very specific order that has to go in. We can definitely talk more on that later. I just, i dont want to overwhelm you today. But at the end of the day. 

The first of the month is just our process that we run every first at zero utc. So its usually like the night before. Its two scripts. Prod support runs them. Weve been doing it for a very long time. Takes a couple of hours. Once its done, the agents are refreshed and we go on with that month. The caveat. To first of the month are things called midmonth refreshes. Youre probably going to see these quite often when youre looking at irss from the qa. 

Perspective potentially is because of what youre going to be doing um the only thing with midmonth refreshes is that it simulates the first the month the only thing is is that we can only guarantee first the month when were talking like an agent perspective the midmonth refreshes are basically the same thing just were not going to do both the sponsee and the sponsor so when something occurs that refreshes an agent automatically, it creates. 

Creates a new eligibility status and a new history line for that agent. Theres only, what is that? Four things that can do it. Sponsor changes. So lets say i went in front of the committee and i was like, i dont like my sponsor because of x, y, and z. And they approved it. Its really uncommon. Can it happen? Yes. The most common thing are like people that are on lois or have contracts. So we are removing buffers, but thats a different day. 

So lets just say i get a sponsor change. I no longer want to be your sponsee, i want to be rosettas sponsee. It gets approved, support goes in and makes that change. Because i am going to have a sponsor change and because i was also your sponsee, we both in theory are having sponsor changes, sponsee or sponsor changes, were going to refresh. Im going to fall off of your account and im going to go on to rosettas. So if you had somebody in the wing who was kind of weighted. 

To fall off as an flqa because of this midmonth refresh, you could either gain or lose people. The system doesnt care if theres anything else going on. Its just simply going to clear your benchmark cash and create you a new eligibility status history anytime you have a refresh. The only difference is these are the only events that create something thats not first month. So it isnt script driven. Sponsor changes. If you have a new recruit. 

Lets just say you recruit donna, and donna now converts to active in the system. Because youre getting a new fla, you refresh. If i go inactive because im leaving exp, youre losing an fla, so youre going to refresh. And then the last thing that we havent talked about yet is the new age and grace period. So if you have an fla who triggers or expires from a new age and grace period,. 

Period, it creates a refresh. And all this means in the world of irss is this. Again, a lot of these things are going to seem really complicated at first. I promise you as more time goes on, its all going to click because they all tie into the same meaning. Its just what triggers it. Again, you have your benchmark cache. This is what is upcoming. Then you have your eligibility status. This is what is current. 

Their current status. Then you have the history. This is just the rows of everything, every time. Can i make this smaller? Oh, i can. Every time you get a new history row, these down here, its because the benchmark cache dumped into the eligibility status. Every time that pot tips over and dumps into here, you get a new history line. Just tells you what happened. So that way you could look back if you needed to. 

So if you had an agent who, here you go, heres a good suggestion. Lets just say we were gonna run first of the month on january 1st. Were looking at this agent. Thered be another row here that said 112023. And if you scrolled all the way over to the updated reasons, youd see first of the month script. I forget what the actual wording is, but it tells you that it was the first of the month script. In this case,. 

This is obviously a new agent, but these are what we would consider midmonth refreshes. Anything thats not on the first. If you scroll all the way over again, irss is great at documenting things. I love it. Its always been this way. Its going to tell you exactly why. So here you go. A partner was updated. So domestic partnerships, if people are married. 

They basically become one human in the grid and the idea of irss. So that updated. We created a midmonth. Here you go. Heres the new age and grace period. It doesnt tell you. It just tells if its activating or expiring. Youd have to look. But theres a new age and grace period. And then. You know, they got a new agent. So at sla and sla, all of those created mid month events. If you were to look at someone. 

Who, lets do 783. I believe this is who i want. Okay, heres a better example. So granted, this is the lower environment, but this is an actual agent whos with us. So you see how all of these, ill make this bigger, you see how all of these are on the first? Theyre all kind of at like weird times, because this is just the time that the script gets put in. So this would be an agent who has never had a midmonth refresh, first of the month script. 

This can also happen and you can even see like over here uh where is that where did it go so this was me uh this was justin you know this is back when i was in support so you know theres a few of us that would run the script um if this person had midmonth updates there would be other dates in there i wouldnt spend a whole lot of time personally trying to like really put the light bulb on midmonth refreshes. 

Only big thing to know is that its not the first of the month script and that theres a handful of things that can cause it. And when it does happen, the same process takes place where it takes the. No, go back. The benchmark cache dumps it into the status and makes a new history line. So normally. Oh, come on. When ive trained new people in support, ive. 

Ive always just kind of done this. Granted, im very crappy at making these. So it goes this way. And then, wow, theyre too close together. But then it goes that way. So benchmark cache dumps into his status. Status makes a new history line. Thats literally it. Whether or not its first of the month or a mid month, its the only thing to really need to kind of high level understand. Already kind of a lot of. 

Any major questions? I know you probably, i know a lot of this probably hasnt like solidified, but anything from like a, i just dont understand kind of perspective? 

Trinidad. 

Can you hear me? Can you repeat the last line? Yes, i was just wondering, i was going to move on to new age and grace period, but i wanted to check to see if you had any kind of questions for midmonth refreshes. No. Okay, perfect. New age and grace period, i will be honest, this confused me for a while. Again, i would just make sure that. 

That you understand the high level right now, a lot of the stuffs gonna click. New agent grace period is just the first time an agent ever qualifies as an flqa. So obviously i can come on and come off being qualified throughout my time with exp, but i only have one first. Its the same thing in everything. It doesnt matter what youre talking about. You only can do anything once first. So the first time an agent ever qualifies. 

Whether or not its from multiple transactions or one transaction, we guarantee them six months of eligibility. Thats the only time, outside of them meeting that five,000 or whatever the production benchmark is, we guarantee them six months. The only difference is between a new agent grace period, youre gonna also see nagp a lot, mainly just because typing out new agent grace periods time consuming, and a regular agent who qualifies is this right here. An agent will come on. 

Away and theyre gonna fall off right away. I know we havent talked too too much about that but in a normal scenario where an agent meets lets just say its my third time being qualified and its my transaction closed on im not just going to come on 122 because me simply closing a file that qualifies me isnt a midmonth refresh. Nothing about that made my account refresh and nothing about that made my sponsor refresh. 

Account refresh for them to notice me. However, when we run first of the month, i become qualified, my sponsor then sees that im qualified. On a new agent grace period scenario, i close the file on 122 today and its the first time ive ever qualified, that is a refresh event right here. New age and grace period starting or expiring. So im going to refresh being the person that had the file. 

And because im your fla, youre going to refresh and youre going to see that i came on as an flqa for you. The difference is, is because this is its own refresh event immediately in six months. So its on 722, im going to fall off. Because im my own refresh event. Im not gonna hang around as an flqa for you until first of the month because i created. 

A midmonth refresh this is very common because most agents obviously have a new age and grace period once in their history of us being with exp i used to get it really calm i used to get really confused early on the easiest thing for me and it might not be the same thing for everybody was just understanding this theres no difference other than i come on right away and i come off right away because im my own triggering event new age and grace period thats it. 

After my new age and grace period expires, i fall right into line of the rolling sixmonth period and the first of the month refreshes. This glossary right here, pal, is honestly probably something that i would keep. I mean, this documentation is the same stuff, honestly, thats on all the other stuff. Its just a little bit more highlevel. I wanted to use the next thirty minutes to kind of put some of our learnings into action. 

And i tried to break this down to be, you know, these arent super complicated. I did try to trick you a few times. But the first tab, and you can obviously go straight in here on that first tab, qualifying transactions. And on c and d, ill read the scenario to you. And on c and d, if you want to check which box. Okay. You think it is. And then well discuss the why behind it. So that way you have a. 

Cheat sheet basically to kind of go back to with actual scenarios so well start on qualifying transactions so this is simply just this piece what is a qualifying transaction will we look at it to determine if we count it towards flqa not is the agent flqa so if its a sale type transaction with four,000 gci, is it qualifying or not qualifying? 

Not qualifying. Why? Because we need minimum 5000 gci for qualifying. No. Keep in mind two different things here. So youve got, youre correct if we were talking flqa. Right now, were just simply talking transactions. So any transaction is qualifying unless its a personal sale or an other type file with gci lower than one,000. So let me bring this. Lets just do this. Insert up. 

Yeah, its qualifying. Correct. So this ones qualifying. Mainly just because its not a personal sale, not another type file, so the gci doesnt matter. Yeah, correct. Yes. All right, so lets look at this one. So a lease rental, so its another type. Gci is 7,500, and its a personal sale. Does it qualify or not qualify? Its not qualifying. Why? Because its a personal sale. Correct. Okay. Could you go? 

Both listing and sale, gci 850. Qualifying. Correct. Yeah, because its not a personal sale, not another type file, so we dont care. Correct. Okay, so keep on going. Referral with a gci of 999. Not qualifying. Why? Because its the other type file and we need at least one,000 gci. 

**You 36:06**:
Correct. 

**Others 36:06**:
Correct. 

**You 36:07**:
All right. 

**Others 36:07**:
All right. 

**You 36:07**:
Listing, gci, 1,000. 

**Others 36:07**:
Listing, gci, 1,000. 

**You 36:08**:
Qualified. 

**Others 36:09**:
Qualifying. 

**You 36:09**:
Yep. Bpo, 1,000. Qualified. Yep. 

**Others 36:14**:
Yep. 

**You 36:15**:
Sale, 150. 

**Others 36:16**:
Bpo, 1,000. 

**You 36:16**:
Qualified. Lease, 2,000. 

**Others 36:17**:
Qualifying. 

**You 36:18**:
Qualified. Correct. Yep. 

**Others 36:19**:
Yep. Sale, 150. 

**You 36:20**:
Let me freeze this too. 

**Others 36:21**:
Qualifying. Lease, 2,000. Lease. Qualifying. Because its a 2,000. Yeah. Let me freeze this too because. 

Im going to forget where im at. Okay, and then both listing and sale, seven,000 gci personal sale. Not qualifying because of personal sale. Correct. And then sale type, gci 250. Qualifying. Correct. Look at you go. So, you got all of those right, and all your reasons were correct, too. This right here is pivotal. It seems small when we look at. 

Things really individually. But this right here is a huge backbone of everything within irss. Is the file qualifying? Yes or no. This that you learned right here is going to tie into calculations as well. This isnt just specific to flqa. I just like to start with it on this side because i think a lot of it, once you get this as a foundation, a lot of the other stuff, we dont have to then potentially review it when were talking maybe more complicated. The other side. 

This is what you were initially looking at so this ones going to get a little bit more complicated so you have a sale type file with a gci of four zero with an actual close date of one twentytwo 2024 we run two one 2024 refresh are they qualified or not qualified as an flqa not qualified why? Because we have only 4000. 

And we need five,000 minimum gci. Correct. Okay, so second one. Lease rental, seventyfive,000 gci, or seven,500, sorry, cant read today. Personal sale with an actual close date of 22, and we ran the refresh on 31. Qualified, not qualified. 

I think not qualified. Hi, why? 

Because of personal self. Correct. Because the transaction itself doesnt qualify, i dont care about the 7,500 gci because we didnt count it. So you are correct. Did not count because of personal sale. Perfect. Okay, lets get a little bit more indepth here. So now we have two transactions. We have a both listing and sale with a gci of 850 with an actual close date of 22. Look at the dates here. Try to not let me trick. 

You and then you have a type sale with a gci of 5000 with an actual close date of three two if we run the first of the month refresh on three one are they qualified yes or no no why because uh we uh we are refreshing at uh refreshing on the three one and the second uh second type the second uh the second transaction is closest as three two then this. 

Transaction is gets calculated in the next month in uh you are correct refresh uh four one would be qualified i cant type either today qualified good job you are killing it all right, lets get a little bit trickier. So youve got three files now. A type referral with 999, close date of 34. Then you have a sale type file, gci of 2000. 

Close date 36. And then elise with two,000. Actual close date 38. We run the refresh on 51. Are they qualified yes or no? No. Why? Because for referral we need at least 1000 gci and if we add the 2000 and 2000 it gets the 4000 but not get minimum 5000. 

Correct. Fourk gci between the sale and lease. Does not reach the minimum. Im gonna say too, payal, this scenario right here, or something like it, is honestly one of the most common that we see among agents. Again, being on the qa side, you guys are kind of sometimes creating your own scenarios based off of whatever youre testing, but from a holistic point of view, this is very common. Agents have multiple. 

They kind of all do different things. So depending on what month of the refresh were looking at depends on how we look at these files. So great job on that one. Next one, were getting a little easier and they get a little harder again. So listing thousand gci for two and then sale four,200, six one, but were gonna talk about a refresh in december. Are they qualified or not qualified? Keep in mind that rolling. 

Six months. I think not qualify. Okay, why? Because if we calculated the rolling six period from twelve, then the first month is the sixth. Correct. So we would take into consideration. 

You are killing it. Thank you. 

I cannot type today though, rolling six month period. First month we look back to is june, which is six. Oh my gosh. So the four, two transaction would not be counted. Correct. All right. Just a few more. Um, weve got plenty of time. Uh, so a bpo with a thousand closing on four, three, and then a listing of six,000 closing on. 

Five one were gonna refresh on six one qualified or not qualified qualified okay why because we have a six thousand uh we have a seven thousand actually you are right oh my gosh i need to clearly warm up my hands today it is cold here i am not typing well all right a handful more so again, going back to three. 

So we have a sale with 150 gci, closed date of 51. And then a lease with four,000 gci on 52. And then a listing with three,000 gci on 61. We run the refresh on 71. Am i qualified or not qualified? Qualified. Okay. Because we reached at five,000. Correct. 

Whats an fla? Whats an foqa? What are qualifying transactions? And did i qualify? Now, dont get me wrong. I could have given you some crazy scenarios over here to really fight the rolling six month period to see if i could trick you. But ultimately, it would be like understanding pemdas and then being able to do algebra. Its the same thing. Its just how complicated the scenarios are. So i would keep that in mind. These were very basic ones. 

But i also dont know if its really important right now to try and trick you with, like, the rolling six months. You seem to get it. Its not complicated once that light bulb goes off. We just look back every month. And then obviously have to do the math as to whether or not its qualifying. Keep in mind that when we are talking minimums, again, and i know that donna and cynthia are probably going to drill this into, the configurations over here are going to be your best friends. 

The gci for the lease rentals for the u.s., were talking about that 1,000. And then that production benchmark gci minimum, were talking that 5,000. But if i wanted to know what it was for greece, id click on greece, scroll down, and actually they changed these configuration settings around. So its still 5,000. And then the gci actually instead of 1,000, its 1,200. So, completely up to you. If youve got a killer brain and can memorize these things, man, im jealous. I personally cant, so. 

I really do rely on these configurations because everything that you would need to answer these questions, even if i tricked you and said, were going to look at, you know, uks qualifying criteria, am i still qualified or not? Same thought, same, everything applies, just that those one,000 and five,000 change. But the foundation of everything is the same. Im going to go ahead and stop the recording. 

