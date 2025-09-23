---
number: "15"
title: "A Thing Like Me"
slug: "a-thing-like-me"
kind: "chapter"
source: "The Shallows"
status: "draft"
---

# A Thing Like Me

## 导读
> 待补充：概述本章核心观点、阅读路径或背景提示。

## English Original
It was one of the odder episodes in the history of computer science, yet also one of the more telling. Over the course of a few months in 1964 and 1965, Joseph Weizenbaum, a forty-one-year-old computer scientist at the Massachusetts Institute of Technology, wrote a software application for parsing written language, which he programmed to run on the university’s new time-sharing system. A student, sitting at one of the system’s terminals, would type a sentence into the computer, and Weizenbaum’s program, following a set of simple rules about English grammar, would identify a salient word or phrase in the sentence and analyze the syntactical context in which it was used. The program would then, following another set of rules, transform the sentence into a new sentence that had the appearance of being a response to the original. The computer-generated sentence would appear almost instantly on the student’s terminal, giving the illusion of a conversation.

In a January 1966 paper introducing his program, Weizenbaum provided an example of how it worked. If a person typed the sentence “I am very unhappy these days,” the computer would need only know that the phrase “I am” typically comes before a description of the speaker’s current situation or state of mind. The computer could then recast the sentence into the reply

“How long have you been very unhappy these days?” The program worked, Weizenbaum explained, by first applying “a kind of template to the original sentence, one part of which matched the two words ‘I am’ and the remainder [of which] isolated the words ‘very unhappy these days.’” It then used an algorithmic “reassembly kit,” tailored to the template, that included a rule specifying that “any sentence of the form ‘I am BLAH’” should be “transformed to ‘How long have you been BLAH,’ independently of the meaning of BLAH.” 1

Weizenbaum’s application was a product of its time. During the 1950s and ’60s, the enthusiasm for computers, software programming, and artificial intelligence gave rise not only to the idea that the human brain is a type of computer but to the sense that human language is the output of one of the algorithms running inside that computer. As David Golumbia explains in The Cultural Logic of Computation, a new breed of “computational linguists,” led by Weizenbaum’s MIT colleague Noam Chomsky, posited that the form of the “natural language”

that people speak and write reflects “the operation of the computer inside the human mind that performs all linguistic operations.” 2 In a 1958 article in the journal Information and Control, Chomsky had written that “one possible method for describing a grammar is in terms of a program for a universal Turing machine.” 3 What made the computationalist theory so compelling was that it came wrapped in a seductive “penumbra of technological newness,” writes Golumbia.

It offered a “mechanic clarity,” replacing language’s human “messiness” with “a clean internal computer. ”4 By reverse-engineering the way people talk, you could discover language’s underlying code, which you could then replicate as software.

Weizenbaum named his program ELIZA, after Eliza Doolittle, the cockney flower girl who, in George Bernard Shaw’s Pygmalion, learns to speak proper English under the tutelage of the haughty phonetics professor Henry Higgins. To make the simulated conversations a little more interesting, Weizenbaum also gave his artificial interlocutor a persona—that of a Rogerian psychotherapist. The choice, as he explained in his paper, was a pragmatic one. Using a technique developed by the psychologist Carl Rogers in the 1940s, Rogerian therapists pretended, in their conversations with patients, to have no understanding of the world. For the most part, they simply parroted their patients’ statements back to them in the form of banal,

open-ended questions or comments. Knowing that the naïveté was a pose, the patients were free to attribute to their therapists “all sorts of background knowledge, insights and reasoning ability.” The Rogerian persona, Weizenbaum recognized, had “a crucial psychological utility”

for ELIZA: it suggested that the program’s vacuity masked some sort of real intelligence.

Weizenbaum provided a transcript of part of an exchange between ELIZA and a young woman who had been an early tester of the program (the machine’s responses are in italic type): Men are all alike.

In what way?

They’re always bugging us about something or other.

Can you think of a specific example?

Well, my boyfriend made me come here.

Your boyfriend made you come here.

He says I’m depressed much of the time.

I am sorry to hear you are depressed.

It’s true. I am unhappy.

Do you think coming here will help you to be not unhappy?

I need some help, that much seems certain.

What would it mean to you if you got some help?

Perhaps I could learn to get along with my mother.

Tell me more about your family.

My mother takes care of me.

Who else in your family takes care of you?

My father.

Your father.

You are like my father in some ways.

What resemblance do you see?

You are not very aggressive but I think you don’t want me to notice that.

What makes you think I am not very aggressive?

You don’t argue with me.

Why do you think I don’t argue with you?

You are afraid of me.

Does it please you to believe I am afraid of you?

My father is afraid of everybody. 5

In commenting on his creation, which he acknowledged to be a modest and even slightly silly contribution to the fledgling field of natural-language processing, Weizenbaum observed how easy it is for computer programmers to make machines “behave in wondrous ways, often sufficient to dazzle even the most experienced observer.” But as soon as a program’s “inner workings are explained in language sufficiently plain to induce understanding,” he continued,

“its magic crumbles away; it stands revealed as a mere collection of procedures, each quite comprehensible. The observer says to himself ‘I could have written that.’” The program goes

“from the shelf marked ‘intelligent’ to that reserved for curios.” 6

But Weizenbaum, like Henry Higgins, was soon to have his equilibrium disturbed. ELIZA quickly found fame on the MIT campus, becoming a mainstay of lectures and presentations about computing and time-sharing. It was among the first software programs able to demonstrate the power and speed of computers in a way that laymen could easily grasp. You didn’t need a background in mathematics, much less computer science, to chat with ELIZA. Copies of the

program proliferated at other schools as well. Then the press took notice, and ELIZA became, as Weizenbaum later put it, “a national plaything. ”7 While he was surprised by the public’s interest in his program, what shocked him was how quickly and deeply people using the software

“became emotionally involved with the computer,” talking to it as if it were an actual person.

They “would, after conversing with it for a time, insist, in spite of my explanations, that the machine really understood them.” 8 Even his secretary, who had watched him write the code for ELIZA “and surely knew it to be merely a computer program,” was seduced. After a few moments using the software at a terminal in Weizenbaum’s office, she asked the professor to leave the room because she was embarrassed by the intimacy of the conversation. “What I had not realized,” said Weizenbaum, “is that extremely short exposures to a relatively simple computer program could induce powerful delusional thinking in quite normal people.” 9

Things were about to get stranger still. Distinguished psychiatrists and scientists began to suggest, with considerable enthusiasm, that the program could play a valuable role in actually treating the ill and the disturbed. In an article in the Journal of Nervous and Mental Disease, three prominent research psychiatrists wrote that ELIZA, with a bit of tweaking, could be “a therapeutic tool which can be made widely available to mental hospitals and psychiatric centers suffering a shortage of therapists.” Thanks to the “time-sharing capabilities of modern and future computers, several hundred patients an hour could be handled by a computer system designed for this purpose.” Writing in Natural History, the prominent astrophysicist Carl Sagan expressed equal excitement about ELIZA’s potential. He foresaw the development of “a network of computer therapeutic terminals, something like arrays of large telephone booths, in which, for a few dollars a session, we would be able to talk with an attentive, tested, and largely non-directive psychotherapist. ”10

In his paper “Computing Machinery and Intelligence,” Alan Turing had grappled with the question “Can machines think?” He proposed a simple experiment for judging whether a computer could be said to be intelligent, which he called “the imitation game” but which soon came to be known as the Turing test. It involved having a person, the “interrogator,” sit at a computer terminal in an otherwise empty room and engage in a typed conversation with two other people, one an actual person and the other a computer pretending to be a person. If the interrogator was unable to distinguish the computer from the real person, then the computer, argued Turing, could be considered intelligent. The ability to conjure a plausible self out of words would signal the arrival of a true thinking machine.

To converse with ELIZA was to engage in a variation on the Turing test. But, as Weizenbaum was astonished to discover, the people who “talked” with his program had little interest in making rational, objective judgments about the identity of ELIZA. They wanted to believe that ELIZA was a thinking machine. They wanted to imbue ELIZA with human qualities

—even when they were well aware that ELIZA was nothing more than a computer program following simple and rather obvious instructions. The Turing test, it turned out, was as much a test of the way human beings think as of the way machines think. In their Journal of Nervous and Mental Disease article, the three psychiatrists hadn’t just suggested that ELIZA could serve as a substitute for a real therapist. They went on to argue, in circular fashion, that a psychotherapist was in essence a kind of computer: “A human therapist can be viewed as an information processor and decision maker with a set of decision rules which are closely linked to short-range and long-range goals.” 11 In simulating a human being, however clumsily, ELIZA encouraged human beings to think of themselves as simulations of computers.

The reaction to the software unnerved Weizenbaum. It planted in his mind a question he had

never before asked himself but that would preoccupy him for many years: “What is it about the computer that has brought the view of man as a machine to a new level of plausibility?” 12 In 1976, a decade after ELIZA’s debut, he provided an answer in his book Computer Power and Human Reason. To understand the effects of a computer, he argued, you had to see the machine in the context of mankind’s past intellectual technologies, the long succession of tools that, like the map and the clock, transformed nature and altered “man’s perception of reality.” Such technologies become part of “the very stuff out of which man builds his world.” Once adopted, they can never be abandoned, at least not without plunging society into “great confusion and possibly utter chaos.” An intellectual technology, he wrote, “becomes an indispensable component of any structure once it is so thoroughly integrated with the structure, so enmeshed in various vital substructures, that it can no longer be factored out without fatally impairing the whole structure.”

That fact, almost “a tautology,” helps explain how our dependence on digital computers grew steadily and seemingly inexorably after the machines were invented at the end of the Second World War. “The computer was not a prerequisite to the survival of modern society in the post-war period and beyond,” Weizenbaum argued; “its enthusiastic, uncritical embrace by the most

‘progressive’ elements of American government, business, and industry made it a resource essential to society’s survival in the form that the computer itself had been instrumental in shaping.” He knew from his experience with time-sharing networks that the role of computers would expand beyond the automation of governmental and industrial processes. Computers would come to mediate the activities that define people’s everyday lives—how they learn, how they think, how they socialize. What the history of intellectual technologies shows us, he warned, is that “the introduction of computers into some complex human activities may constitute an irreversible commitment.” Our intellectual and social lives may, like our industrial routines, come to reflect the form that the computer imposes on them.13

What makes us most human, Weizenbaum had come to believe, is what is least computable about us—the connections between our mind and our body, the experiences that shape our memory and our thinking, our capacity for emotion and empathy. The great danger we face as we become more intimately involved with our computers—as we come to experience more of our lives through the disembodied symbols flickering across our screens—is that we’ll begin to lose our humanness, to sacrifice the very qualities that separate us from machines. The only way to avoid that fate, Weizenbaum wrote, is to have the self-awareness and the courage to refuse to delegate to computers the most human of our mental activities and intellectual pursuits, particularly “tasks that demand wisdom. ”14

In addition to being a learned treatise on the workings of computers and software, Weizenbaum’s book was a cri de coeur, a computer programmer’s passionate and at times self-righteous examination of the limits of his profession. The book did not endear the author to his peers. After it came out, Weizenbaum was spurned as a heretic by leading computer scientists, particularly those pursuing artificial intelligence. John McCarthy, one of the organizers of the original Dartmouth AI conference, spoke for many technologists when, in a mocking review, he dismissed Computer Power and Human Reason as “an unreasonable book” and scolded Weizenbaum for unscientific “moralizing. ”15 Outside the data-processing field, the book caused only a brief stir. It appeared just as the first personal computers were making the leap from hobbyists’ workbenches to mass production. The public, primed for the start of a buying spree that would put computers into most every office, home, and school in the land, was in no mood to entertain an apostate’s doubts.



WHEN A CARPENTER picks up a hammer, the hammer becomes, so far as his brain is concerned, part of his hand. When a soldier raises a pair of binoculars to his face, his brain sees through a new set of eyes, adapting instantaneously to a very different field of view. The experiments on pliers-wielding monkeys revealed how readily the plastic primate brain can incorporate tools into its sensory maps, making the artificial feel natural. In the human brain, that capacity has advanced far beyond what’s seen in even our closest primate cousins. Our ability to meld with all manner of tools is one of the qualities that most distinguishes us as a species. In combination with our superior cognitive skills, it’s what makes us so good at using new technologies. It’s also what makes us so good at inventing them. Our brains can imagine the mechanics and the benefits of using a new device before that device even exists. The evolution of our extraordinary mental capacity to blur the boundary between the internal and the external, the body and the instrument, was, says University of Oregon neuroscientist Scott Frey, “no doubt a fundamental step in the development of technology.” 16

The tight bonds we form with our tools go both ways. Even as our technologies become extensions of ourselves, we become extensions of our technologies. When the carpenter takes his hammer into his hand, he can use that hand to do only what a hammer can do. The hand becomes an implement for pounding and pulling nails. When the soldier puts the binoculars to his eyes, he can see only what the lenses allow him to see. His field of view lengthens, but he becomes blind to what’s nearby. Nietzsche’s experience with his typewriter provides a particularly good illustration of the way technologies exert their influence on us. Not only did the philosopher come to imagine that his writing ball was “a thing like me” he also sensed that he was becoming a thing like it, that his typewriter was shaping his thoughts. T. S. Eliot had a similar experience when he went from writing his poems and essays by hand to typing them. “Composing on the typewriter,” he wrote in a 1916 letter to Conrad Aiken, “I find that I am sloughing off all my long sentences which I used to dote upon. Short, staccato, like modern French prose. The typewriter makes for lucidity, but I am not sure that it encourages subtlety.” 17

Every tool imposes limitations even as it opens possibilities. The more we use it, the more we mold ourselves to its form and function. That explains why, after working with a word processor for a time, I began to lose my facility for writing and editing in longhand. My experience, I later learned, was not uncommon. “People who write on a computer are often at a loss when they have to write by hand,” Norman Doidge reports. Their ability “to translate thoughts into cursive writing” diminishes as they become used to tapping keys and watching letters appear as if by magic on a screen. 18 Today, with kids using keyboards and keypads from a very young age and schools discontinuing penmanship lessons, there is mounting evidence that the ability to write in cursive script is disappearing altogether from our culture. It’s becoming a lost art. “We shape our tools,” observed the Jesuit priest and media scholar John Culkin in 1967, “and thereafter they shape us.” 19

Marshall McLuhan, who was Culkin’s intellectual mentor, elucidated the ways our technologies at once strengthen and sap us. In one of the most perceptive, if least remarked, passages in Understanding Media, McLuhan wrote that our tools end up “numbing” whatever part of our body they “amplify. ”20 When we extend some part of ourselves artificially, we also distance ourselves from the amplified part and its natural functions. When the power loom was invented, weavers could manufacture far more cloth during the course of a workday than they’d been able to make by hand, but they sacrificed some of their manual dexterity, not to mention some of their “feel” for fabric. Their fingers, in McLuhan’s terms, became numb. Farmers,

similarly, lost some of their feel for the soil when they began using mechanical harrows and plows. Today’s industrial farm worker, sitting in his air-conditioned cage atop a gargantuan tractor, rarely touches the soil at all—though in a single day he can till a field that his hoe-wielding forebear could not have turned in a month. When we’re behind the wheel of our car, we can go a far greater distance than we could cover on foot, but we lose the walker’s intimate connection to the land.

As McLuhan acknowledged, he was far from the first to observe technology’s numbing effect. It’s an ancient idea, one that was given perhaps its most eloquent and ominous expression by the Old Testament psalmist:

Their idols are silver and gold,

The work of men’s hands.

They have mouths, but they speak not;

Eyes have they, but they see not;

They have ears, but they hear not;

Noses have they, but they smell not;

They have hands, but they handle not;

Feet have they, but they walk not;

Neither speak they through their throat.

They that make them are like unto them;

So is every one that trusteth in them.

The price we pay to assume technology’s power is alienation. The toll can be particularly high with our intellectual technologies. The tools of the mind amplify and in turn numb the most intimate, the most human, of our natural capacities—those for reason, perception, memory, emotion. The mechanical clock, for all the blessings it bestowed, removed us from the natural flow of time. When Lewis Mumford described how modern clocks helped “create the belief in an independent world of mathematically measurable sequences,” he also stressed that, as a consequence, clocks “disassociated time from human events.” 21 Weizenbaum, building on Mumford’s point, argued that the conception of the world that emerged from timekeeping instruments “was and remains an impoverished version of the older one, for it rests on a rejection of those direct experiences that formed the basis for, and indeed constituted, the old reality.” 22 In deciding when to eat, to work, to sleep, to wake up, we stopped listening to our senses and started obeying the clock. We became a lot more scientific, but we became a bit more mechanical as well.

Even a tool as seemingly simple and benign as the map had a numbing effect. Our ancestors’

navigational skills were amplified enormously by the cartographer’s art. For the first time, people could confidently traverse lands and seas they’d never seen before—an advance that spurred a history-making expansion of exploration, trade, and warfare. But their native ability to comprehend a landscape, to create a richly detailed mental map of their surroundings, weakened.

The map’s abstract, two-dimensional representation of space interposed itself between the map reader and his perception of the actual land. As we can infer from recent studies of the brain, the loss must have had a physical component. When people came to rely on maps rather than their own bearings, they would have experienced a diminishment of the area of their hippocampus devoted to spatial representation. The numbing would have occurred deep in their neurons.

We’re likely going through another such adaptation today as we come to depend on computerized GPS devices to shepherd us around. Eleanor Maguire, the neuroscientist who led the study of the brains of London taxi drivers, worries that satellite navigation could have “a big

effect” on cabbies’ neurons. “We very much hope they don’t start using it,” she says, speaking on behalf of her team of researchers. “We believe [the hippocampal] area of the brain increased in grey matter volume because of the huge amount of data [the drivers] have to memorize. If they all start using GPS, that knowledge base will be less and possibly affect the brain changes we are seeing. ”23 The cabbies would be freed from the hard work of learning the city’s roads, but they would also lose the distinctive mental benefits of that training. Their brains would become less interesting.

In explaining how technologies numb the very faculties they amplify, to the point even of

“autoamputation,” McLuhan was not trying to romanticize society as it existed before the invention of maps or clocks or power looms. Alienation, he understood, is an inevitable by-product of the use of technology. Whenever we use a tool to exert greater control over the outside world, we change our relationship with that world. Control can be wielded only from a psychological distance. In some cases, alienation is precisely what gives a tool its value. We build houses and sew Gore-Tex jackets because we want to be alienated from the wind and the rain and the cold. We build public sewers because we want to maintain a healthy distance from our own filth. Nature isn’t our enemy, but neither is it our friend. McLuhan’s point was that an honest appraisal of any new technology, or of progress in general, requires a sensitivity to what’s lost as well as what’s gained. We shouldn’t allow the glories of technology to blind our inner watchdog to the possibility that we’ve numbed an essential part of our self.



AS A UNIVERSAL medium, a supremely versatile extension of our senses, our cognition, and our memory, the networked computer serves as a particularly powerful neural amplifier. Its numbing effects are equally strong. Norman Doidge explains that “the computer extends the processing capabilities of our central nervous system” and in the process “also alters it.”

Electronic media “are so effective at altering the nervous system because they both work in similar ways and are basically compatible and easily linked.” Thanks to its plasticity, the nervous system “can take advantage of this compatibility and merge with the electronic media, making a single, larger system.” 24

There’s another, even deeper reason why our nervous systems are so quick to “merge” with our computers. Evolution has imbued our brains with a powerful social instinct, which, as Jason Mitchell, the head of Harvard’s Social Cognition and Affective Neuroscience Laboratory, says, entails “a set of processes for inferring what those around us are thinking and feeling.” Recent neuroimaging studies indicate that three highly active brain regions—one in the prefrontal cortex, one in the parietal cortex, and one at the intersection of the parietal and temporal cortices

—are “specifically dedicated to the task of understanding the goings-on of other people’s minds.” Our innate ability for “mind reading,” says Mitchell, has played an important role in the success of our species, allowing us to “coordinate large groups of people to achieve goals that individuals could not. ”25 As we’ve entered the computer age, however, our talent for connecting with other minds has had an unintended consequence. The “chronic overactivity of those brain regions implicated in social thought” can, writes Mitchell, lead us to perceive minds where no minds exist, even in “inanimate objects.” There’s growing evidence, moreover, that our brains naturally mimic the states of the other minds we interact with, whether those minds are real or imagined. Such neural “mirroring” helps explain why we’re so quick to attribute human characteristics to our computers and computer characteristics to ourselves—why we hear a human voice when ELIZA speaks.

Our willingness, even eagerness, to enter into what Doidge calls “a single, larger system”

with our data-processing devices is an outgrowth not only of the characteristics of the digital computer as an informational medium but of the characteristics of our socially adapted brains.

While this cybernetic blurring of mind and machine may allow us to carry out certain cognitive tasks far more efficiently, it poses a threat to our integrity as human beings. Even as the larger system into which our minds so readily meld is lending us its powers, it is also imposing on us its limitations. To put a new spin on Culkin’s phrase, we program our computers and thereafter they program us.

Even at a practical level, the effects are not always as beneficial as we want to believe. As the many studies of hypertext and multimedia show, our ability to learn can be severely compromised when our brains become overloaded with diverse stimuli online. More information can mean less knowledge. But what about the effects of the many software tools we use? How do all the ingenious applications we depend on to find and evaluate information, form and communicate our thoughts, and carry out other cognitive chores influence what and how we learn? In 2003, a Dutch clinical psychologist named Christof van Nimwegen began a fascinating study of computer-aided learning that a BBC writer would later call “one of the most interesting examinations of current computer use and the potential downsides of our increasing reliance on screen-based interaction with information systems.” 26 Van Nimwegen had two groups of volunteers work through a tricky logic puzzle on a computer. The puzzle involved transferring colored balls between two boxes in accordance with a set of rules governing which balls could be moved at which time. One of the groups used software that had been designed to be as helpful as possible. It offered on-screen assistance during the course of solving the puzzle, providing visual cues, for instance, to highlight permitted moves. The other group used a bare-bones program, which provided no hints or other guidance.

In the early stages of solving the puzzle, the group using the helpful software made correct moves more quickly than the other group, as would be expected. But as the test proceeded, the proficiency of the members of the group using the bare-bones software increased more rapidly.

In the end, those using the unhelpful program were able to solve the puzzle more quickly and with fewer wrong moves. They also reached fewer impasses—states in which no further moves were possible—than did the people using the helpful software. The findings indicated, as van Nimwegen reported, that those using the unhelpful software were better able to plan ahead and plot strategy, while those using the helpful software tended to rely on simple trial and error.

Often, in fact, those with the helpful software were found “to aimlessly click around” as they tried to crack the puzzle.27

Eight months after the experiment, van Nimwegen reassembled the groups and had them again work on the colored-balls puzzle as well as a variation on it. He found that the people who had originally used the unhelpful software were able to solve the puzzles nearly twice as fast as those who had used the helpful software. In another test, he had a different set of volunteers use ordinary calendar software to schedule a complicated series of meetings involving overlapping groups of people. Once again, one group used helpful software that provided lots of on-screen cues, and another group used unhelpful software. The results were the same. The subjects using the unhelpful program “solved the problems with fewer superfluous moves [and] in a more straightforward manner,” and they demonstrated greater “plan-based behavior” and “smarter solution paths.” 28

In his report on the research, van Nimwegen emphasized that he controlled for variations in the participants’ fundamental cognitive skills. It was the differences in the design of the software that explained the differences in performance and learning. The subjects using the bare-bones

software consistently demonstrated “more focus, more direct and economical solutions, better strategies, and better imprinting of knowledge.” The more that people depended on explicit guidance from software programs, the less engaged they were in the task and the less they ended up learning. The findings indicate, van Nimwegen concluded, that as we “externalize” problem solving and other cognitive chores to our computers, we reduce our brain’s ability “to build stable knowledge structures”—schemas, in other words—that can later “be applied in new situations. ”29 A polemicist might put it more pointedly: The brighter the software, the dimmer the user.

In discussing the implications of his study, van Nimwegen suggested that programmers might want to design their software to be less helpful in order to force users to think harder. That may well be good advice, but it’s hard to imagine the developers of commercial computer programs and Web applications taking it to heart. As van Nimwegen himself noted, one of the long-standing trends in software programming has been the pursuit of ever more “user-friendly”

interfaces. That’s particularly true on the Net. Internet companies are in fierce competition to make people’s lives easier, to shift the burden of problem solving and other mental labor away from the user and onto the microprocessor. A small but telling example can be seen in the evolution of search engines. In its earliest incarnation, the Google engine was a very simple tool: you entered a keyword into the search box, and you hit the Search button. But Google, facing competition from other search engines, like Microsoft’s Bing, has worked diligently to make its service ever more solicitous. Now, as soon as you enter the first letter of your keyword into the box, Google immediately suggests a list of popular search terms that begin with that letter. “Our algorithms use a wide range of information to predict the queries users are most likely to want to see,” the company explains. “By suggesting more refined searches up front, [we] can make your searches more convenient and efficient. ”30

Automating cognitive processes in this way has become the modern programmer’s stock-in-trade. And for good reason: people naturally seek out those software tools and Web sites that offer the most help and the most guidance—and shun those that are difficult to master. We want friendly, helpful software. Why wouldn’t we? Yet as we cede to software more of the toil of thinking, we are likely diminishing our own brain power in subtle but meaningful ways. When a ditchdigger trades his shovel for a backhoe, his arm muscles weaken even as his efficiency increases. A similar trade-off may well take place as we automate the work of the mind.

Another recent study, this one on academic research, provides real-world evidence of the way the tools we use to sift information online influence our mental habits and frame our thinking. James Evans, a sociologist at the University of Chicago, assembled an enormous database on 34 million scholarly articles published in academic journals from 1945 through 2005. He analyzed the citations included in the articles to see if patterns of citation, and hence of research, have changed as journals have shifted from being printed on paper to being published online. Considering how much easier it is to search digital text than printed text, the common assumption has been that making journals available on the Net would significantly broaden the scope of scholarly research, leading to a much more diverse set of citations. But that’s not at all what Evans discovered. As more journals moved online, scholars actually cited fewer articles than they had before. And as old issues of printed journals were digitized and uploaded to the Web, scholars cited more recent articles with increasing frequency. A broadening of available information led, as Evans described it, to a “narrowing of science and scholarship. ”31

In explaining the counterintuitive findings in a 2008 Science article, Evans noted that automated information-filtering tools, such as search engines, tend to serve as amplifiers of

popularity, quickly establishing and then continually reinforcing a consensus about what information is important and what isn’t. The ease of following hyperlinks, moreover, leads online researchers to “bypass many of the marginally related articles that print researchers”

would routinely skim as they flipped through the pages of a journal or a book. The quicker that scholars are able to “find prevailing opinion,” wrote Evans, the more likely they are “to follow it, leading to more citations referencing fewer articles.” Though much less efficient than searching the Web, old-fashioned library research probably served to widen scholars’ horizons: “By drawing researchers through unrelated articles, print browsing and perusal may have facilitated broader comparisons and led researchers into the past.” 32 The easy way may not always be the best way, but the easy way is the way our computers and search engines encourage us to take.

Before Frederick Taylor introduced his system of scientific management, the individual laborer, drawing on his training, knowledge, and experience, would make his own decisions about how he did his work. He would write his own script. After Taylor, the laborer began following a script written by someone else. The machine operator was not expected to understand how the script was constructed or the reasoning behind it; he was simply expected to obey it. The messiness that comes with individual autonomy was cleaned up, and the factory as a whole became more efficient, its output more predictable. Industry prospered. What was lost along with the messiness was personal initiative, creativity, and whim. Conscious craft turned into unconscious routine.

When we go online, we, too, are following scripts written by others—algorithmic instructions that few of us would be able to understand even if the hidden codes were revealed to us. When we search for information through Google or other search engines, we’re following a script. When we look at a product recommended to us by Amazon or Netflix, we’re following a script. When we choose from a list of categories to describe ourselves or our relationships on Facebook, we’re following a script. These scripts can be ingenious and extraordinarily useful, as they were in the Taylorist factories, but they also mechanize the messy processes of intellectual exploration and even social attachment. As the computer programmer Thomas Lord has argued, software can end up turning the most intimate and personal of human activities into mindless

“rituals” whose steps are “encoded in the logic of web pages.” 33 Rather than acting according to our own knowledge and intuition, we go through the motions.



WHAT EXACTLY WAS going on in Hawthorne’s head as he sat in the green seclusion of Sleepy Hollow and lost himself in contemplation? And how was it different from what was going through the minds of the city dwellers on that crowded, noisy train? A series of psychological studies over the past twenty years has revealed that after spending time in a quiet rural setting, close to nature, people exhibit greater attentiveness, stronger memory, and generally improved cognition. Their brains become both calmer and sharper. The reason, according to attention restoration theory, or ART, is that when people aren’t being bombarded by external stimuli, their brains can, in effect, relax. They no longer have to tax their working memories by processing a stream of bottom-up distractions. The resulting state of contemplativeness strengthens their ability to control their mind.

The results of the most recent such study were published in Psychological Science at the end of 2008. A team of University of Michigan researchers, led by psychologist Marc Berman, recruited some three dozen people and subjected them to a rigorous, and mentally fatiguing, series of tests designed to measure the capacity of their working memory and their ability to exert top-down control over their attention. The subjects were then divided into two groups. Half

of them spent about an hour walking through a secluded woodland park, and the other half spent an equal amount of time walking along busy downtown streets. Both groups then took the tests a second time. Spending time in the park, the researchers found, “significantly improved” people’s performance on the cognitive tests, indicating a substantial increase in attentiveness. Walking in the city, by contrast, led to no improvement in test results.

The researchers then conducted a similar experiment with another set of people. Rather than taking walks between the rounds of testing, these subjects simply looked at photographs of either calm rural scenes or busy urban ones. The results were the same. The people who looked at pictures of nature scenes were able to exert substantially stronger control over their attention, while those who looked at city scenes showed no improvement in their attentiveness. “In sum,”

concluded the researchers, “simple and brief interactions with nature can produce marked increases in cognitive control.” Spending time in the natural world seems to be of “vital importance” to “effective cognitive functioning. ”34

There is no Sleepy Hollow on the Internet, no peaceful spot where contemplativeness can work its restorative magic. There is only the endless, mesmerizing buzz of the urban street. The stimulations of the Net, like those of the city, can be invigorating and inspiring. We wouldn’t want to give them up. But they are, as well, exhausting and distracting. They can easily, as Hawthorne understood, overwhelm all quieter modes of thought. One of the greatest dangers we face as we automate the work of our minds, as we cede control over the flow of our thoughts and memories to a powerful electronic system, is the one that informs the fears of both the scientist Joseph Weizenbaum and the artist Richard Foreman: a slow erosion of our humanness and our humanity.

It’s not only deep thinking that requires a calm, attentive mind. It’s also empathy and compassion. Psychologists have long studied how people experience fear and react to physical threats, but it’s only recently that they’ve begun researching the sources of our nobler instincts.

What they’re finding is that, as Antonio Damasio, the director of USC’s Brain and Creativity Institute, explains, the higher emotions emerge from neural processes that “are inherently slow. ”35 In one recent experiment, Damasio and his colleagues had subjects listen to stories describing people experiencing physical or psychological pain. The subjects were then put into a magnetic resonance imaging machine and their brains were scanned as they were asked to remember the stories. The experiment revealed that while the human brain reacts very quickly to demonstrations of physical pain—when you see someone injured, the primitive pain centers in your own brain activate almost instantaneously—the more sophisticated mental process of empathizing with psychological suffering unfolds much more slowly. It takes time, the researchers discovered, for the brain “to transcend immediate involvement of the body” and begin to understand and to feel “the psychological and moral dimensions of a situation.” 36

The experiment, say the scholars, indicates that the more distracted we become, the less able we are to experience the subtlest, most distinctively human forms of empathy, compassion, and other emotions. “For some kinds of thoughts, especially moral decision-making about other people’s social and psychological situations, we need to allow for adequate time and reflection,”

cautions Mary Helen Immordino-Yang, a member of the research team. “If things are happening too fast, you may not ever fully experience emotions about other people’s psychological states. ”37 It would be rash to jump to the conclusion that the Internet is undermining our moral sense. It would not be rash to suggest that as the Net reroutes our vital paths and diminishes our capacity for contemplation, it is altering the depth of our emotions as well as our thoughts.

There are those who are heartened by the ease with which our minds are adapting to the

Web’s intellectual ethic. “Technological progress does not reverse,” writes a Wall Street Journal columnist, “so the trend toward multitasking and consuming many different types of information will only continue.” We need not worry, though, because our “human software” will in time

“catch up to the machine technology that made the information abundance possible.” We’ll

“evolve” to become more agile consumers of data.38 The writer of a cover story in New York magazine says that as we become used to “the 21st-century task” of “flitting” among bits of online information, “the wiring of the brain will inevitably change to deal more efficiently with more information.” We may lose our capacity “to concentrate on a complex task from beginning to end,” but in recompense we’ll gain new skills, such as the ability to “conduct 34 conversations simultaneously across six different media.” 39 A prominent economist writes, cheerily, that “the web allows us to borrow cognitive strengths from autism and to be better infovores.” 40 An Atlantic author suggests that our “technology-induced ADD” may be “a short-term problem,”

stemming from our reliance on “cognitive habits evolved and perfected in an era of limited information flow.” Developing new cognitive habits is “the only viable approach to navigating the age of constant connectivity. ”41

These writers are certainly correct in arguing that we’re being molded by our new information environment. Our mental adaptability, built into the deepest workings of our brains, is a keynote of intellectual history. But if there’s comfort in their reassurances, it’s of a very cold sort. Adaptation leaves us better suited to our circumstances, but qualitatively it’s a neutral process. What matters in the end is not our becoming but what we become. In the 1950s, Martin Heidegger observed that the looming “tide of technological revolution” could “so captivate, bewitch, dazzle, and beguile man that calculative thinking may someday come to be accepted and practiced as the only way of thinking.” Our ability to engage in “meditative thinking,” which he saw as the very essence of our humanity, might become a victim of headlong progress.42 The tumultuous advance of technology could, like the arrival of the locomotive at the Concord station, drown out the refined perceptions, thoughts, and emotions that arise only through contemplation and reflection. The “frenziedness of technology,” Heidegger wrote, threatens to

“entrench itself everywhere. ”43

It may be that we are now entering the final stage of that entrenchment. We are welcoming the frenziedness into our souls.

## 中文翻译·直译
> 待翻译：严格贴近原文句式与信息点。

## 中文翻译·意译
> 待翻译：在保持核心信息前提下适度润色表达。

## 关键概念
- 待整理：本章核心概念及简要释义。

## 衍生讨论
- 待拓展：思考题、讨论点或延伸阅读建议。
