---
title: "In Defense of Jensen Huang: Yes or No Is Not an Audit"
date: "2026-12-03"
categories: ["Artificial Intelligence", "Technology Policy"]
tags: ["NVIDIA", "Export Controls", "Congress", "TikTok", "Supply Chains"]
excerpt: "Congress treated gaps in supply-chain visibility as evidence of dishonesty. The public record gives us good reason to push back."
cover: "nvidia.png"
---

I usually write about renderers, low-level systems, and infrastructure. Watching the December 3 Senate Banking Committee hearing, I kept thinking about a rule I rely on when debugging a production incident: reconstruct what people could see at the time. What you learn afterward can change your understanding of the failure. It can't tell you what someone knew before the evidence arrived.

That's why I'm defending Jensen Huang and NVIDIA here. Senators on both sides used questions that made uncertainty sound like an admission and a complicated supply chain sound like something one company could see end to end. The public deserves answers about where restricted chips went. The hearing too often made it harder to give an honest one. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls)

A false choice gives the witness two answers while leaving out a plausible third. In a public hearing, that can be a dishonest way to manufacture outrage. The senator gets a clip whichever answer the witness gives, and constituents lose the part of the exchange that could tell them what actually happened. The incentive is bipartisan. An under-oath confrontation fits in a short video. The timeline and records needed to evaluate it take work to assemble and explain.

## How Warren turned a question about the count into a test of truthfulness

In October, Bloomberg asked Huang about NVIDIA's dealings with Megaspeed. This was the answer Warren returned to at the hearing. [Bloomberg interview](https://bloomberg.com/news/articles/2026-10-29/nvidia-ceo-says-ties-to-company-under-spying-probe-were-normal) · [Reuters’ reproduction of the quote](https://www.investing.com/news/stock-market-news/nvidias-huang-says-dealings-with-firm-in-us-spy-probe-were-normal-according-to-bloomberg-news-reports-4984950)

> **Huang, to Bloomberg:** “We’ve studied all their deployments of our GPUs and counted every one.”

At the hearing, Warren offered two options. Huang could admit he'd lied, or he could tell her right then how many chips NVIDIA sold to Megaspeed and which went to China. He denied lying and said he believed Megaspeed hadn't diverted chips. Warren then restated his Bloomberg comment as a claim that he knew where every chip went. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [Hearing video and unofficial transcript](https://tommyxtopher.substack.com/p/jensen-huang-senate-hearing-12-03)

> **Sen. Warren:** “You are under oath, I remind you. Was that a true statement?”
>
> **Huang:** “Megaspeed …” *[Begins to answer.]*
>
> **Sen. Warren:** “Was that a true statement?” *[Presses for an]* “easy yes or no.”

When Huang defended his earlier statements as truthful, Warren asked whether he was now testifying under oath that he knew for a fact the chips hadn't been diverted to China.

That's the false binary. **Concede the statement was untrue and look like you lied then. Stand by it and look like you're lying now.** The first answer lets Warren treat an inaccurate statement as an admission of deliberate deception. The second lets her treat Huang's defense of what he said in October as a fresh guarantee under oath, judged against everything that had surfaced by December. Either way, Huang sounds like a liar before he's had a chance to explain what NVIDIA actually knew at the time.

The answer Warren cut short was where that distinction could have come out. Huang could have explained what NVIDIA counted, why he believed the count supported his statement when he made it, and what he could say with confidence by the time of the hearing. A good-faith belief can turn out to be wrong. Whether Huang had a solid basis for his assurance is something Congress could test against the records. Interrupting the explanation stripped away the very information you'd need to make that judgment, including whether he was speaking in good faith at the time.

Huang's wording was sweeping, and Warren had every reason to ask what his team counted. A site check can establish what was installed when the team visited. Sales records tell you what moved through documented channels. Establishing where units ended up requires evidence about downstream transfers. If later evidence shows a chip reached China, the next question is when that evidence became available. To judge Huang's original assurance, I'd want three answers on the record: what the team verified, what it told him before the interview, and whether it told him about any gaps. Those answers would give the committee a way to distinguish an accurate statement, a sincere but overbroad claim, and deliberate deception.

We got a glimpse of what that questioning could look like when Senator Mike Crapo followed up. He asked Huang to confirm the scope of his belief about Megaspeed at that time and then asked about the affiliates Huang had mentioned. Huang pointed to site visits and the company's investigation, said NVIDIA was still learning about the affiliates, and described a separate diversion case he knew of. That exchange put a customer-specific claim, an open line of inquiry, and an acknowledged instance of diversion on the record. Each one gives investigators a different lead to pursue. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [Hearing video and unofficial transcript](https://tommyxtopher.substack.com/p/jensen-huang-senate-hearing-12-03)

The federal timeline gives us a concrete reason to take NVIDIA's defense seriously. Commerce and Justice say investigators requested NVIDIA's records in May 2025, that U.S. and Singaporean authorities conducted an end-use check in June, and that NVIDIA put Megaspeed on its no-sell list that same month. A company can cut off a customer when the risk warrants it while investigators are still establishing what happened to particular shipments. That's what makes the no-sell decision relevant. It shows NVIDIA took a precaution while the investigation was still open. [Joint Commerce and Justice Department statement](https://www.justice.gov/opa/pr/joint-statement-department-commerce-and-department-justice-megaspeed-investigation)

There's a similar distinction in the board's decision to reinstate Huang. The board said it received input from senior U.S. officials and concluded that his return posed no national security risk. The board also said its independent committee would continue its investigation. Huang's account of an unresolved chip-diversion inquiry can coexist with a government assessment about the risk of his return. Given the assessment the board described, what evidence did senators have for a charge as serious as Senator Ruben Gallego's accusation that Huang had sold out his country? [NVIDIA board announcement](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director) · [Hearing video and unofficial transcript](https://tommyxtopher.substack.com/p/jensen-huang-senate-hearing-12-03)

## The same shortcut in two other exchanges

Warren also pressed Huang on what NVIDIA told Commerce in its export-license applications. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [Hearing video and unofficial transcript](https://tommyxtopher.substack.com/p/jensen-huang-senate-hearing-12-03)

> **Sen. Warren, paraphrased:** Did NVIDIA tell Commerce that China's military had no motive to rely on diverted chips?
>
> **Huang, paraphrased:** NVIDIA's position was that the Chinese military was unlikely to depend on American technology.

A military may have reason to use a technology when it can get it and still be reluctant to depend on that technology. The distinction matters if you're asking whether NVIDIA misrepresented something on a government form. Warren said the committee had access to the applications. Start with the actual passage and ask Huang to explain what the company meant and what evidence it relied on.

The closing exchange about Alibaba made a similar move with time. The questioning took Huang's description of why Megaspeed having an anchor customer was welcome when it was formed and pressed him as though he'd endorsed that relationship in the present. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [Hearing video and unofficial transcript](https://tommyxtopher.substack.com/p/jensen-huang-senate-hearing-12-03)

> **Huang:** “No, we were talking about when Megaspeed was formed.”

Both dates matter. Congress could ask what due diligence NVIDIA did at onboarding, what it learned afterward, and whether it would approve the same relationship today. Each answer would tell us something about the company's decisions. Huang had already clarified which period he meant. Continuing to debate whether he was still delighted gave the hearing another dramatic moment and left those questions unanswered.

## Republicans used the same shortcut

Republican committee chair Tim Scott asked whether national security had been jeopardized wittingly or unwittingly. That was a good distinction. Then he gave Huang an ultimatum. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [ABC News account of Scott’s remarks](https://abcnews.com/Politics/live-updates/jensen-huang-testimony-nvidia/?entryId=138633911&id=138611876)

> **Sen. Scott:** “You can be part of the clean-up crew or the cover-up crew.”

The line makes for a clip. The preceding question is what investigators can actually work with. A manufacturer can cooperate and still have to say it lacks evidence about a reseller's customer. If Congress treats that answer as ducking responsibility, it gives the witness every incentive to sound more certain than the records justify.

Senator Katie Britt's questions about selling chips to China made the same mistake in a different way. She pressed for a yes or no on whether NVIDIA's products should be sold there. Huang distinguished older-generation technology from the most advanced chips and conditioned any sales on U.S. policy. That's a position Congress can disagree with. Flatten it into a yes and you lose the distinction that would matter when writing an export rule. Flatten it into a no and you erase the policy Huang was advocating. [Senate hearing and recording](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [Hearing video and unofficial transcript](https://tommyxtopher.substack.com/p/jensen-huang-senate-hearing-12-03)

## We saw the same thing with TikTok

At the 2023 House hearing, Rep. Bob Latta asked whether ByteDance staff in China could access U.S. user data. When TikTok CEO Shou Zi Chew started to explain where the data was stored and what was still being deleted, Latta pressed for a binary answer. The underlying concern was legitimate. The answer still depended on which data, whose credentials, and whether they were talking about the system as it existed that day or the one TikTok was promising through Project Texas. Rep. Kat Cammack did better when she pinned the question to the present. [Official House hearing transcript, pp. 33 and 40](https://www.govinfo.gov/content/pkg/CHRG-118hhrg53839/pdf/CHRG-118hhrg53839.pdf)

> **Chew:** “After Project Texas, no.”
>
> **Rep. Cammack:** “I am not asking after Project Texas. I am asking now.”

That's the part I wish the Senate had borrowed. A precise yes-or-no question can get you somewhere. It needs a defined claim and a defined point in time. Otherwise, an executive who explains the limits of the answer sounds evasive, and the executive who breezes past them gets rewarded for confidence.

## What would actually help stop diversion?

Start with the record each participant can produce. Ask NVIDIA to show which deployments it verified and what it did when it saw a discrepancy. Ask distributors and operators to reconcile the hardware they received with the hardware they passed on or installed. Ask Commerce what its end-use checks can establish and where it needs more authority or resources. A separate federal case, Operation Gatekeeper, shows what concrete evidence looks like. A Houston company and its owner pleaded guilty, and the plea agreement lays out the controlled GPUs and unlawful transactions underlying the case. That is the standard of specificity I want Congress to bring to each allegation. [Justice Department account](https://www.justice.gov/usao-sdtx/pr/us-authorities-shut-down-major-china-linked-ai-tech-smuggling-network) · [Plea agreement, factual basis](https://www.justice.gov/usao-sdtx/media/1420206/dl?inline=#page=6)

NVIDIA has also announced that it will require Fleet Intelligence for non-U.S. neocloud providers and continue site checks after shipment. Congress can ask how much of the distribution chain the program actually covers, what the tool verifies, and how quickly an unexplained device gets investigated. That's a concrete way to hold NVIDIA to its commitments and give the company credit for doing work that can make diversion harder. [NVIDIA compliance announcement](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs)

When a production system fails, the person who tells me exactly where their visibility ends has given me something I can use. Huang deserved room to explain where NVIDIA's visibility ended. When Congress spends that time staging a credibility fight, the public gets an apparent villain and inherits the same unanswered questions. I'd judge the next hearing by whether it can identify which control failed, who could have caught it, and what has changed since. What I expect, given the way these hearings go, is that we'll walk away knowing about as much as we did before and a hell of a lot angrier at whoever took the most hits, because we were told to be.
