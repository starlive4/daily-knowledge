# Who Governs the Commons?

## How cooperation emerges without central control

**December 23, 2026 · Institutional economics · Game theory · Complex systems · 10–15 minute reading**

[中文版](article-zh.md)

![Cattle grazing on Epsom Common, England, 2005](https://upload.wikimedia.org/wikipedia/commons/9/9d/Cattle_grazing_on_Epsom_Common_-_geograph.org.uk_-_44130.jpg)

*Photograph: cattle grazing on Epsom Common, England, 2005 — a real example of grazing on common land, not the hypothetical numerical model below. [Roger Miller](https://commons.wikimedia.org/wiki/File:Cattle_grazing_on_Epsom_Common_-_geograph.org.uk_-_44130.jpg), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).*

## 1. A problem that engineering alone cannot solve

Imagine ten engineers sharing a computing server with 100 CPU cores. Each engineer wants to finish a simulation as quickly as possible. Instead of requesting ten cores, one requests thirty; another requests fifty.

Soon, the machine is overloaded. Processes compete for memory and computation time. Extra context switching may reduce efficiency. Everyone is pursuing a reasonable individual goal, yet the system performs worse.

An obvious technical solution is to introduce a scheduler. But suppose the engineers have equal authority and no administrator can impose a rule. Could they agree on a fair allocation themselves? How would they enforce it? Would their agreement survive when someone could gain by breaking it?

The fundamental question is no longer about hardware. It is about the **institutions** — rules, expectations and arrangements — that govern the use of a shared resource.

## 2. Four kinds of economic goods

Economists distinguish goods using two properties:

- **Excludability:** how easily can access be restricted?
- **Rivalry:** does one person's use reduce what is available to others?

| | Rivalrous | Non-rivalrous |
|---|---|---|
| Access can be restricted | Private goods: food, clothing | Club goods: a paid digital library with spare capacity |
| Access is difficult to restrict | Common-pool resources: open fisheries, groundwater | Public goods: street lighting, national defence |

![Two-by-two classification of economic goods by rivalry and excludability](assets/goods-classification-en.svg)

***Figure 1.** Common-pool resources combine rival use with costly exclusion. The examples are conditional on access rules and capacity.*

A mathematical theorem can be used by many people at once. One person's knowledge of it does not reduce anyone else's access to that knowledge. In contrast, once someone catches a fish, that particular fish cannot be caught by someone else.

A **common-pool resource** combines rival use with difficult or costly exclusion. Notice that the fish swimming in an accessible lake and the fish already in someone's kitchen have different economic characteristics: the latter can be privately possessed even if the former belonged to a common resource.

The categories also depend on conditions. A toll road may behave like a club good while uncongested, but additional drivers can reduce everyone else's benefit when it becomes congested. A server protected by accounts can exclude outsiders, yet its capacity may function as a common-pool resource *among members of a group* when internal access is difficult to restrict.

Classifying a resource is not simply a matter of asking who legally owns it.

## 3. Why individually rational decisions can produce collective losses

In his influential 1968 essay, Garrett Hardin described the problem of a shared pasture [1]. Consider our own simplified model of ten farmers using a pasture.

Each additional cow brings its owner an extra $100 in profit but causes $150 in environmental damage shared equally among all ten farmers.

The owner bears only $15 of that damage. Their individual net benefit is:

$$
100-\frac{150}{10}=85.
$$

The collective net benefit is different:

$$
100-150=-50.
$$

| Effect | Individual owner | Entire community |
|---|---:|---:|
| Additional profit | $100 | $100 |
| Environmental damage | −$15 | −$150 |
| Net benefit | +$85 | −$50 |

There is no arithmetic contradiction. The other nine farmers lose $15 each, so $85 minus $135 is exactly −$50.

![Diverging bar chart showing individual net benefit of 85 dollars and community net loss of 50 dollars](assets/individual-collective-en.svg)

***Figure 2.** Individual and collective net benefits calculated from the hypothetical pasture model.*

This is a **negative externality**: some of the cost of an action falls on others. If every farmer follows the same incentive, the resource may be degraded. Importantly, nobody needs to be malicious or irrational for such a result to occur.

Suppose there are $n$ farmers, private benefit $B$, and total damage $D$, shared equally. The conflict appears when

$$
B-\frac{D}{n}>0,\qquad B-D<0.
$$

Together, these conditions mean $D/n < B < D$. If the group grows while total damage and private benefit remain constant, the actor bears a smaller fraction of the damage. These assumptions are hypothetical, not measurements of an actual pasture.

Ask yourself: if you want to change the result, is asking people to be less selfish enough? Or could you change the incentives so that restraint becomes individually beneficial?

## 4. A third possibility: self-governance

Two familiar responses to resource overuse are private ownership and external regulation. Private ownership may help when costs can be contained within a clearly defined property. External regulation may be appropriate when an independent authority can monitor and enforce sensible limits.

Political scientist Elinor Ostrom investigated a third possibility: resource users can sometimes organize and enforce their own rules. Her book *Governing the Commons* (1990) examines both successful and unsuccessful institutions managing shared resources [2]. She received the 2009 Nobel Memorial Prize in Economic Sciences for her work on economic governance [3].

![Elinor Ostrom on December 9, 2009](https://thumb.wikimedia.org/wikipedia/commons/thumb/a/af/Nobel_Laureate_Elinor_Ostrom_%28Economics%29_2_%284171860780%29.jpg/960px-Nobel_Laureate_Elinor_Ostrom_%28Economics%29_2_%284171860780%29.jpg)

*Photograph: Elinor Ostrom, December 9, 2009. [US Embassy Sweden](https://commons.wikimedia.org/wiki/File:Nobel_Laureate_Elinor_Ostrom_%28Economics%29_2_%284171860780%29.jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).*

This does not mean that every community can cooperate automatically, or that markets and governments are unnecessary. It means that the relevant institutions vary, and a single universal prescription misses important differences.

A community might define who may use a pasture, agree on herd limits, appoint people to monitor grazing, and establish a procedure to resolve disputes. Such rules are neither unrestricted access nor necessarily a hierarchy imposed from outside.

## 5. Irrigation: the infrastructure is only half the system

Consider an irrigation canal delivering water to farms. The upstream farmers can take water first, leaving less for the downstream farmers. However, everyone may depend on cooperation to keep the canal functioning.

In an illustrative arrangement, members could agree on a rotating distribution schedule. Each member contributes labour or money toward repairs. The community observes whether members take their agreed share and has a procedure to handle violations.

![Schematic irrigation canal connecting upstream, midstream, and downstream farms with shared governance](assets/irrigation-system-en.svg)

***Figure 3.** A conceptual illustration of irrigation governance; it does not depict a specific Nepalese irrigation system.*

Ostrom's research on irrigation in Nepal presents evidence against the assumption that government-managed systems necessarily outperform farmer-managed ones [4, 5]. This is not a claim that traditional infrastructure is always superior. Rather, engineering improvements must be assessed together with the arrangements that govern water allocation and maintenance.

![Irrigation canal from Itram Khola in Chanaute, Surkhet, Nepal, 2016](https://thumb.wikimedia.org/wikipedia/commons/thumb/7/7f/Chanaute_12.jpg/960px-Chanaute_12.jpg)

*Photograph: irrigation canal in Chanaute, Birendranagar, Surkhet, Nepal, 2016. A real example of local irrigation infrastructure; this particular canal is not identified here as one of Ostrom's study sites. [Janak Poudel](https://commons.wikimedia.org/wiki/File:Chanaute_12.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

Imagine replacing a canal that required frequent collective repairs with a more durable structure. The technical improvement might reduce maintenance needs, but it could also change the bargaining relationship between upstream and downstream users. Whether the final outcome improves depends on how rules and behaviour adapt.

An engineer asks whether the canal is physically reliable. Institutional economics asks a complementary question: are the relationships that keep it working and allocate its water reliable?

## 6. How the future changes the present

Game theory provides a useful simplified explanation. Imagine two farmers choosing either to cooperate (C) or exploit (D). The numbers below are hypothetical payoffs, listed for A and B respectively.

| | B cooperates | B exploits |
|---|---|---|
| A cooperates | (3, 3) | (0, 5) |
| A exploits | (5, 0) | (1, 1) |

If B cooperates, A can improve their immediate payoff from 3 to 5 by exploiting. If B exploits, A gets 1 instead of 0 by also exploiting. The same logic holds for B. Mutual exploitation is the one-period Nash equilibrium: neither can improve their payoff by changing their own action alone.

Yet mutual cooperation gives both players more than mutual exploitation.

Now imagine that the game repeats indefinitely. Both farmers agree to cooperate unless someone exploits; after a violation, both exploit forever. This is called a **grim-trigger strategy**. Assume actions can be observed, and future payoffs are discounted by a factor $\delta$, with $0\leq\delta<1$ [6].

The value of continuing to cooperate is a geometric series:

$$
V_C=3+3\delta+3\delta^2+\cdots=\frac{3}{1-\delta}.
$$

The value of exploiting once and then receiving the lower payoff forever is:

$$
V_D=5+\frac{\delta}{1-\delta}.
$$

Cooperation is preferable when

$$
\frac{3}{1-\delta}\geq5+\frac{\delta}{1-\delta}.
$$

Multiplying by $1-\delta$ gives $3\geq5-4\delta$, or

$$
\boxed{\delta\geq0.5.}
$$

| Discount factor | Cooperation | Exploit once, then mutual exploitation |
|---:|---:|---:|
| 0.4 | 5.00 | 5.67 |
| 0.5 | 6.00 | 6.00 |
| 0.8 | 15.00 | 9.00 |

![Discounted payoff curves for cooperation and immediate exploitation intersect at discount factor 0.5 and payoff 6](assets/repeated-game-en.svg)

***Figure 4.** Curves calculated directly from the two payoff equations. The crossover at δ = 0.5 follows from these hypothetical payoffs.*

Under these assumptions, continued cooperation can be supported by self-interest when enough value is placed on future outcomes. The threshold is specific to these payoffs and the chosen strategy; it is not a universal constant.

Real life complicates the model. People can misunderstand an action, forget a promise, face an unexpected emergency, or disagree about a rule. Permanent punishment may destroy cooperation after one accidental mistake. Monitoring, communication and proportionate consequences can matter more than an unforgiving strategy.

This is where the game-theory model and empirical institutional research meet: rules change what participants can expect from each other.

## 7. The architecture of durable institutions

Ostrom identified recurring features of institutions that have managed common resources over long periods [2, 4, 5]. Here is a practical interpretation of eight principles:

| Feature | Why it helps |
|---|---|
| Know who and what is covered | Reduces conflict over access. |
| Fit rules to local conditions | Avoids requirements disconnected from the real system. |
| Let affected users help revise rules | Draws on local knowledge and strengthens legitimacy. |
| Observe use and resource conditions | Makes violations and depletion detectable. |
| Apply proportionate, escalating penalties | Discourages violations without destroying cooperation unnecessarily. |
| Provide accessible dispute resolution | Resolves ambiguity before conflict grows. |
| Recognize users' ability to organize | Protects workable local arrangements from arbitrary disruption. |
| Coordinate at several levels when necessary | Addresses problems too large for one local group. |

These are findings about institutional design, not a checklist that guarantees success. For example, transparent monitoring may reveal excessive water extraction, but it cannot solve the problem if powerful users can ignore every consequence.

A useful analogy is the architecture of a distributed software system. Defined interfaces, observable states, validation rules and error-handling procedures help components coordinate. Human institutions also need coordination, although humans can interpret rules, negotiate exceptions and deliberately change their objectives.

## 8. From water systems to distributed computing

Bitcoin provides an interesting analogy. Independent nodes check blocks against consensus rules, while participants decide which software to run. A disagreement about protocol changes cannot necessarily be resolved by one administrator ordering every participant to upgrade.

Compare this with a water-sharing community: both systems need rules, observation, and ways to deal with behaviour that violates shared expectations.

The analogy has limits. Many protocol validation decisions are deterministic: given the same inputs and relevant rules, they produce the same result. Human conflicts frequently involve ambiguous evidence, competing values and negotiations. Bitcoin itself is also not a straightforward example of a common-pool natural resource.

The lesson is not that an irrigation community should use a blockchain. It is that no single decision-maker is always necessary for coordination, and that decentralized systems still require rules and mechanisms for dealing with disagreement.

## 9. Polycentric governance

*Polycentric* describes arrangements with multiple centres of decision-making. For a river basin, local communities might determine the timing of irrigation while broader institutions coordinate overall extraction limits and handle disputes between communities.

![Polycentric governance schematic connecting regional coordination, local communities, and individual users](assets/polycentric-governance-en.svg)

***Figure 5.** A simplified example of coordination across scales, with local decision-making and connections among communities.*

Local decision-making can use detailed information that would be expensive for a remote authority to obtain. Regional coordination can address effects that cross local boundaries. These levels may overlap, negotiate and sometimes conflict; polycentric governance is not simply a hierarchy or a synonym for decentralization [4].

The connection to domain decomposition in numerical computing is instructive: divide responsibilities into manageable parts, but preserve coordination where parts interact. Unlike numerical subdomains, human groups may disagree about objectives, power and the distribution of costs.

Local institutions can fail through capture by powerful members, discrimination or poor coordination. Some problems require external enforcement or broader authority. The goal is not to declare one organization inherently best, but to determine which arrangements match the problem.

## 10. The intellectual lesson

When a system fails, we often look for a person to blame. Sometimes blame is appropriate; but a deeper analysis also asks what incentives, information and enforcement mechanisms produce the observed result.

In material science, large-scale properties arise partly from interactions between smaller components. Social outcomes likewise emerge from individual interactions. Unlike physical particles, people can deliberately redesign the rules under which they interact.

A group of rational people does not necessarily produce a rational collective outcome. Durable institutions can help align individual interests and collective welfare — but only under conditions that must be investigated rather than assumed.

## Key vocabulary

| Word or phrase | Plain English definition |
|---|---|
| Irrigation | Supplying water to land for crops. |
| Analogy | A comparison based on a relevant similarity. |
| Deterministic | Producing the same result under the same relevant conditions and inputs. |
| Polycentric | Having multiple centres of decision-making. |
| River basin | An area of land whose water drains into a river and its tributaries. |
| Domain decomposition | Dividing a computational domain into coordinated subdomains. |
| Reciprocity | Responding to others' actions in kind, or exchanging mutual benefits. |
| Quantitative | Related to quantities that can be measured numerically. |
| Externality | An effect of an action on others not fully reflected in the actor's own costs or benefits. |

## References

1. Hardin, G. (1968). *The Tragedy of the Commons*. Science, 162(3859), 1243–1248. [DOI](https://doi.org/10.1126/science.162.3859.1243)
2. Ostrom, E. (1990). *Governing the Commons: The Evolution of Institutions for Collective Action*. Cambridge University Press. [DOI](https://doi.org/10.1017/CBO9780511807763)
3. Royal Swedish Academy of Sciences (2009). [Prize in Economic Sciences: press release](https://www.nobelprize.org/uploads/2018/06/press-7.pdf).
4. Ostrom, E. (2009). [Beyond Markets and States: Polycentric Governance of Complex Economic Systems](https://www.nobelprize.org/uploads/2018/06/ostrom_lecture.pdf). Nobel Prize lecture.
5. Ostrom, E. (1993). *Design principles in long-enduring irrigation institutions*. Water Resources Research, 29(7), 1907–1912. [DOI](https://doi.org/10.1029/92WR02991)
6. MIT OpenCourseWare. [Infinitely-Repeated Games, Lecture 15, Game Theory with Engineering Applications](https://live.ocw.mit.edu/courses/6-254-game-theory-with-engineering-applications-spring-2010/5a158a7558165d0e22b5b27fcfa01713_MIT6_254S10_lec15.pdf).

## Test your understanding

1. A lake is freely accessible to local residents, and every fish caught reduces the number available to others. How should the fishery be classified within that community?
   - A. Private good
   - B. Public good
   - C. Common-pool resource
   - D. Club good
2. Twenty farmers share a pasture. One additional cow creates $80 in private profit and $200 in total damage, shared equally. What are the individual and collective net benefits?
   - A. +$70 and −$120
   - B. +$80 and −$200
   - C. −$120 and +$70
   - D. +$70 and +$120
3. In the repeated-game model above, when the discount factor is 0.4, which strategy has the higher discounted payoff given the other player follows the grim-trigger strategy?
   - A. Permanent mutual cooperation
   - B. Exploit immediately, then experience mutual exploitation
   - C. Both are equal
   - D. The discount factor cannot affect the result
