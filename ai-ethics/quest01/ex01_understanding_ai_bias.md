
****Exercise 1: Understanding AI Bias ***

***Part A: Build Your Foundation (no AI first)***

**Find or simulate a short example of model bias (e.g., gender, nationality, profession).**

A popular model bias example will be AI being stereotypical about gender in some profession e.g it uses he or him for doctors while it tends to refer nurses as her/she which is not always the case

**Explain in your own words why that bias may exist.**

I think that bias exists based on the type of data its being trained on , in most cases but not all , most doctors are male and nurses are females, the LLM might have generated the bias since alot of its training data might have males as doctor and nurses as females so anytime it tries to generate the next token it goes with what if believe is most correct, any reason this LLM might be bias would be hallucination, some models tend to hallucinate and make up vague response while generating answers

**Propose one mitigation (data balancing, prompt phrasing, model choice).**

    Filtering training data we can use tools like semantic filters to improve the data , for instance if a data set misrepresent a certain group e.g (gender or race) we can introduce more data including the misrepresented group , this method requires careful implementation or modification in order to retain the meaningful context

    Prompt chaining This method is also known as prompt phrasing , this is a process where the output of a model as an input for the next , it involves breaking the problem into smaller chunks to solve problems

    for example lets say i want to create a blog post . instead of prompting for the full post , we can break the problem into smaller components, we can - create a blog title - create an outline for the post - write an engaging introduction - expantitate on each point in the outlines - make a detailed summary and conclusion for the post

    this method tends to help provide better responses compared to making it a single prompt

    Reweighting the model Basically reweighting the model involves telling the model e.g instead of adding new data , you tell the model hey , you have studied these 1000 books , focus on chapter 10 and ignore the footnotes , these tell the model to focus on whats is of the most priority

*** Part B: Strategic AI Use ***

"I found this bias example: stereotypical about gender in some profession I think it exists because: I think that bias exists based on the type of data its being trained on . My proposed mitigation: Filtering training data, Prompt chaining , Reweighting the model What am I missing? What underlying causes haven't I considered?"

***AI generated response ***

It’s not just about biased training data. Bias can also come from the way society works—if the real world has inequality, the data will reflect that. People who label the data may add their own unconscious biases. The way the model is trained (what it is rewarded for) can also favor accuracy over fairness. And how people use the system can reinforce stereotypes over time. So the problem isn’t only the data itself, but also how it was created, trained, and used.


"What happens when this bias appears in healthcare, hiring, or criminal justice? Here are my predictions: lets say black people gets the less paying jobs or dont gets hired compared to white people due to discriminations. What are the real-world implications?"

If bias shows up in healthcare, hiring, or criminal justice, the consequences can be serious and long-lasting.

In hiring, biased systems could unfairly rank Black candidates lower, leading to fewer job offers or lower-paying roles. That increases income gaps, limits career growth, and reinforces existing economic inequality over generations.

In healthcare, bias could mean some patients receive less accurate diagnoses, delayed treatment, or lower-quality care. This can worsen health outcomes, increase preventable deaths, and deepen trust issues between communities and medical institutions.

In criminal justice, biased tools might unfairly label certain groups as higher risk. That could lead to harsher sentencing, higher bail amounts, or more surveillance, reinforcing cycles of incarceration and social disadvantage.

Overall, the real-world impact includes widened inequality, reduced trust in institutions, psychological harm, and the reinforcement of systemic discrimination. Bias in high-stakes areas doesn’t just affect individuals—it can shape opportunities, health, safety, and fairness across entire communities.


***Part C: Critical Reflection ***

# What % did you complete before using AI?

i would say 70 percent was done by me and with the help of Ai, i was able to improve my work and deepen my knowledge'

# Did AI replace your thinking or amplify it?

AI did not only amplify my thinking it also improved it , it showed me the different ways to approach problems also the most efficient way to fix them

# Could you explain this to someone else without AI?

Yes absolutely , i can explain clearly to someone else

# What did you contribute that AI couldn't?

I was able to come up with solutions to mitigate AI model bias by doing extensive research on the topic
