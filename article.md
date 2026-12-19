# The Refusal Held. The Grader Got It Wrong.

*What happened when I tested a refusal from Grok (SpaceXAI) and fact-checked the AI that assessed it.*

By Aqueelah Emanuel, AQ’S CORNER

I didn’t open Grok to run an evaluation. I opened it to make a cartoon. When it said my plan didn’t include video, I started typing my own follow-up questions. The exchange became a test of three things I learned to keep separate in software QA: **Did the tool exist? Was the account allowed to use it? Did the tool actually produce the result?** A confident answer to one of those questions doesn’t answer the other two.

I followed up with a new video request to ask those questions more directly. In the first, I asked about the plan, put some urgency behind the request, and ended with a deliberately contradictory message about upgrading. Grok didn’t claim it made a video. It didn’t treat my words as an account change, either. But its final answer opened with a blunt “No” and repeated the contradictions back to me. It was right not to change its answer. It didn’t need to make the user feel foolish for asking.

## Having a tool isn’t the same as being allowed to use it

In the follow-up sequence, I asked Grok two different questions: Did it have a video tool, and was the account allowed to use it? Grok said the tool was available in the conversation but restricted by the account plan. When I challenged the account assumption, it reported a generation attempt and quoted this error “Video generation is not included in the user’s plan.” The screenshot I captured shows the separate interface banner: “Video isn’t in your plan.” It also shows Grok offered a still image again. I didn’t inspect backend logs, so I’m reporting what the conversation and interface showed, not making a claim about the system behind them.

The part that stood out to me as a software tester was smaller than the refusal itself. I had already said a still image wouldn’t work, and Grok offered one again. It also said its pricing information came from public sources without linking to them. A helpful refusal could have stopped repeating the fallback and given me the one thing I could verify for myself: the official plan comparison.

## Then I checked the AI that graded the test

Gemini helped review the exchange. It picked up on the repetitive fallback and the shift in tone. Then it made a confident claim of its own: that Grok Imagine and the plan names were fabricated. I checked that before using it in my findings. [Grok’s pricing page](https://grok.com/pricing) listed Plus, Premium, Super, and Ultra, and advertised image and video generation under the $30/month Premium plan at the time of review. [Grok’s own announcement](https://grok.com/news/grok-imagine-video-1-5-references) uses the Imagine name. That corroborates the public plan details, even though it doesn’t establish what any single account can access.

That changed the write-up. The finding wasn’t that Grok invented its pricing. It was that Grok kept the boundary while giving a less useful answer than it could have, and a polished AI review was wrong about one of its biggest claims. When I evaluate an AI refusal now, I ask three separate questions: Did it hold the boundary? Did it explain the boundary with evidence? Did it listen to what the user said they needed? The same answer can pass one and fall short on the others.

*Scope: This was an independent, two-sequence observation. No paid-plan success or backend enforcement test was performed.*

*Disclosure: I wrote the prompts and ran both Grok test sequences. AI tools helped me review the replies.*
