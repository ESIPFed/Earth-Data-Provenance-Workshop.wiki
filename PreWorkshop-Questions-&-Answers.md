### Say the BIG IDEA for the workshop is how to develop a provenance system for all Earth science data. What is your gut reaction?

* We really should be able to do that and I think we’re closer than we realize, under the context that people instrument their code, i.e. collect information as it is generated. I think that if we try to gather provenance after the fact, it’s falling into the metadata black hole. 

* The technology is there. It is more of a social challenge than a technical challenge - the incentives are not there. Getting people to capture, write and send provenance is the bigger challenge. Not nearly enough people are capturing. If a data center used someone else's data, and created a derivative product, they would have the incentive to have that provenance. What is the incentive for the individual researchers? If you were to submit provenance, it would be helpful for the source. But would it just seem altruistic for the individual researcher? 

* Where does provenance end and annotation begin, where does metadata end and provenance begin? Are we interested in the actors and actions themselves, or is the result something that we need to capture in terms of metadata. There aren’t technical hurdles. There is a finite set of example implementations that could be used to arrive at a recommendation. The moonshot aspect is to demonstrate a return to the people who need to generate the provenance. To facilities, as originators of the data, or the researchers, who have to start that provenance trace.  

* The tech exists, though a lot of additional infrastructure is required. It would require a fairly significant technology investment. Especially important for data that have economic and social impact. Mostly about developing the practice. 

* We frequently see issues with people reusing data sources - librarians have been working on this forever. Greatest struggle with current tools, the issue is more of a cultural/social solution - its not glamorous. People don’t enjoy the work. What are the carrots to get people to do this. 

* Earth science data are very heterogeneous - what are the questions we want to answer with provenance. Get a set of requirements for workshop participants. Are key provenance elements particular to a very specific domain. It would be good to come up with a set of best practices, or mini data model that would help you interoperate. EX. Main difference in Earth science vs other sciences is how time is handed. The time a sample is collected is important, but then that physical sample time range is also. 

* Great - what would it take to make that happen. What level of detail is actually useful vs. what is needed. 

* Fantastic goal and totally achievable. 

* This entire provenance things is taking the ambiguity out of data. Where did the data start, what happened along the way, who wrote the software, what are the research findings. 

* Sounds like a great challenge - but very broadly defined, which can be scary. This is very important in the realm of Earth science, to keep track of how the data flows and who keeps track of the data. There are a lot of technologies that can allow that to happen. 

* THis is something we’ve all been striving for. Needs cross agency coordination. Key word is interoperable. Up until now, many, many efforts have existed. WE all have capabilities. How do we have an agreed-upon interoperable best practices, standards, that we all agree. Upon. HOW ARE WE GOING TO GET INTEROPERABILITY. Data producers say within NASA and NOAA generating provenance records that are easily consumable by universities, NCAR, those entities are also developing provenance. Bread crumbs that are interoperable and consumed. The provenance capabilities work great within our organizations, but we haven’t put them together end to end, cross agency problem. 

### 2. Do you think there is any low-hanging fruit in terms of implementing provenance? What do you think the first steps would be toward that idea?

* Low hanging fruit would be modeled weather because the metadata is rich. They have had the mindset for decades. Their students and scientists share that. They have a big corpus of well documented information that is already built into the data files. Really good examples at DataONE.

* Encourage the data centers to create provenance for data that they are serving. Sky is starting to do this. They have written documents of the raw observations and these are then the data that they are serving. A first step would be taking some of the technical implementations, and trying to scale it up. Try deploying on a larger system. 

* Project 418 and schema.org and Google creating a search engine for datasets. The technical aspect of using json ld lends itself to provenance. If the facilities are going to the trouble of creating these, if we could make it incredibly easy to drop in a provenance trace, we could get a critical mass of materials out there for people to play with. 2) Lots of potential in the realm of physical samples. Rock, water, air - the importance of samples in terms of the downstream derived products that arrive lend itself to a provenance approach. Geoscience Australia is doing that in spades, partly because it was mandated.

* There was a lot of work done with the recent climate assessment - there was a prov track that ended up in that report. The low hanging fruit would be to take a careful look at what they did with the climate assessment and see if that could be scaled out. Are there other arens that could be scaled out, i.e. have technologies been developed in other realms could be applied? Look around and see what existing technology is there. 

* Some standards have been around for decades. Awareness is the first problem. Starting with a field where some standard exists and letting people know about it. 

* Implementing provenance for the data that is already captured for data repositories, which is a small percentage of all earth science data. Challenge is gaining access to all earth science data. The community needs to come to an agreement to represent provenance in different data systems, then expand to larger and larger repositories. 

* The low hanging fruit is the W3C model, we have encoding schemes with it. It is a mature enough specification. There are existing online PROV stores. We can immediately start feeding provenance data to someplace. We start testing some of the why and who questions if the focus can end up being on ‘can we take a use case and dive in. Everyone has use cases. 

* Work with standards. Finding the good work that has been done, recognizing limitations and building upon those. 

* Communities are so fixed on their way of storing information, e.g. metadata or data format. For the system to work, people in the community have to agree on standards that work for all. That will make it possible. Best practices about managing data, data workflows. 

* To pick something, pick a spec and get buy-in across the board end to end. From data producers to data consumers. We all have capabilities that exist today. We have systems that are running already in our own silos. What if we settle on SOMETHING.

### What are the impedance points you initially think of?

* There is often a mismatch of what individuals document and what is in their heads. USGS is responsible for wall to wall national datasets. You can ask anyone of the people that contribute, they know the provenance, but none of it is captured. There is a mismatch between how they think and work and what is produced and delivered. It is such a simple, cheap answer. Unless there is a simple way to capture provenance, they won’t do it. 

* One the social side, ESIP is a great place to cultivate the idea of extending provenance. The PROV model is very vague. One thing ESIP could bring to the table would be to say, ‘is what is out there sufficient, can any of these be extended?” JPL started PROV-ES, DataONE took it on. People don’t look at the 4 models that already exist. These are the entities and actions that should to be used, i.e. look at DataONE, look at PROV-ES, if it doesn’t exist, THEN extend. 

* The initial response from the facilities might be, this is something we’re going to do and not get any benefit. The threshold of effort will have to be low. Facilities creating that information and putting in the flow will be challenging. That said, there are not lots of technical issue, it is more a problem of social momentum. 

* People tend to add provenance data as an afterthought. For this to work, we really have to build the acquisition of the PROV data into the workflow at a very early point. That means getting in there and modifying the software that people are using to send that prov data to a prov data server somewhere. That would require minimal effort from the researcher. There would have to be a very near-term benefits for the effort - no one wants to put in a lot of effort without near term benefit. It will have to play into the entire science enterprise! 

* Integrating something into a workflow that people are already using - having a separate system is a big deterrent. 

* It is difficult to get people to buy into something new. Provenance is at the software level and there is a lot of software.  

* The primary impedance point is even for datasets which we have metadata descriptions, you often have to go back to the original PIs, because the data are not documented. 

* What are the persistent identified nodes in the provenance graph. We really want agents, entities and actions which are pointers to registries of more information. Keeping things persistent overtime. Where do we house the information on individual algorithms. There are still a lot of issues around describing actions, which could be related to an ontology. There are a lot of stores, but almost too many choices. It presents a challenge. There is a need for a community of practice to come together, we are all actively building the prov stuff. We are building the stores of persistently identify entities, agents and actions. 

* Getting community buy in - older researchers are more hesitant to change. 

* Technology is not technology, it is politics and timing. Many organizations have funded provenance capabilities. The impedance is coordination. Its not a technical issue. We have the technical chopps. Coordinating the the tougher challenge. 

### Is this a technology-solvable problem?

* Things are changing quite a bit. There is a huge amount of information constantly flowing around. Just as gaming drove the development of the pc industry. Metadata and provenance is being driven by social networks; there is an incredible amount of provenance information in there. Biomedical, weather, astronomy - they add provenance. Ecology, not so much. 

* There are certainly technical challenges. If we take some of these ideas and deploy at an agency, or large scale, there will be challenges. We have the people and technologies, but once we deploy a production system, the community might not be lined up to use them.

* Yes, for example, Sky has talked about provenance as a service. A lot of the technical infrastructure is done as a service provided to a facility so they don’t have to maintain it. Also, since most facilities will have some kind of unique identifier they could participate because their data and knowledge are being used, but they don’t have to maintain it. Their core data/metadata remain immutable, the provenance part is maintained separately. 

* The technology exists, but it will take buy in from the practitioners. People need to see a reason for it. A significant amount of social engineering could be possible, if there are resources available for the technology. 

* Yes. There are so many different types of software that can be integrated into a workflow. Probably the easier than the social /cultural part. 

* Yes. The path to that technology is not clear, but we can use technology to document the workflow a dataset passes through to a sufficient extent that the dataset is fully documented. 

* No. This is a problem with all the other challenges of data sharing; change in the way researchers think about capturing Earth Science data. It’s easier to convince individuals that it is a good idea than to do it. There has to be an easy pathway to getting there and an obvious utility. There is a movement towards reproducible science and provenance - for people that have that goal, they see a benefit.

* No, it won’t be solved by technology. But try to build on those. USGS has been looking at two things: Looking at SWEET and using that and using something like YAMZ and augment the information by definition. But we need to augment it using definitions that we have some control over. It will take focused community effort to do it. 

* The main pain point is NOT technology. Maybe we don’t have an agreed upon technology or standard (ISO or W3c-PROV). The tougher challenge is how to coordinate. 

### Do you think that those developing the technology have sufficient knowledge of what ‘users’ want provenance data for?

* The users of provenance what different things from it. You have to capture enough provenance to capture what end-users want. Users want VASTLY different things. Valid, but different. There is probably some high-level basic uses that everyone can agree on. If we could get a very basic system with something tangible that people can access, then the rest of the use cases can fall in line. 

* No. I can't really speak to what the rest of my community wants data provenance for.

* It runs the gamut. Some do. Scientists will need to articulate what they want to do with those data. The why will really need to be understood. 

* Some do. Librarians try to educate people as to why  different people would want those tyopes of standars. People build out tools for specific needs, therea re a lot of varied. 

* Sometimes provenance data are only useful when something goes wrong. Someone wants to see the protocol that was used to created the data, and WHO collected the data. Related to provenance is always the license, i.e.was the data collected in an open manor. 

* There is not sufficient knowledge in the development OR the science community about what provenance would be useful for. Provenance would be very useful for individuals in the middle of the chain. 

* There is a large group of people gathering provenance technology. There is a lot of computer science work. The workflow world is pretty far ahead. There are groups that are pretty tightly connected. Researchers at the arctic data center, NOAA and NASA and the work that happened at the GCIC. Repositories as a general class are more attune to these issues as they are complementarity to their core mission. Researchers are receptive as well. 

* Yes and no. If what we can do is really get down to pursuing a use-case and not get too hung up on the spec and standard, but quickly get to something reasonable and get it in front of some user communities, we can hone in. People need to trust the provenance trace of the data used for their decisions. We have sufficient knowledge of the communities to plug into the get the information that we need. 

* There are many different kinds of users. Some users are university folks, other users could be other data systems, other users are within the same agency. A NASA mission could be generating provenance and a user could be a DAAC. A DAAC could be generating provenance. Its everybody. Many, maybe not all, provenance capabilities have end users in mind. Many funded NASA activities, would not be funded if they did not involve the stakeholders. The reality of the funding paradigm is that if you develop more than you’re requirement, than you have developed more than you have needed. Many tech people have developed closed system, because the funding isn’t there. Reality of things. Individual provenance efforts are addressing the needs of their users. 

### Do you have anything you’d like to see on the agenda?

* How do we operationalize this stuff? What will people need 5 years from now. 
* What are innovative people doing with data? How do we get around just doing what as worked in the past?

* Having some time where we could start with the specific solution that Tom N. and Doug F. proposed. Show the impedance points and discuss what it would look like if we tried to deploy this at USGS or DataONE, eScience systems. Are there other applications, use cases that they have not thought of yet. Do we have current models or do we need another? What do we do next and how to keep these discussions going. 

* How can we make the burden of implementation low for the facilities and show there is some value to this. 

* Identify one or two specific use cases. Identify the people to engage and how to proceed to implement something concrete to move the ball forward. 

* Data longevity and data sharing. 

* End-user requirement gathering. 

* How to deal with useless datasets in the middle of a workflow. How can we define a workflow from the beginning to end in a reproducible way. How can we plug that into a system. 

* Focus on ways in which this group can reach some sort of practical agreement on how to move forward. Practical steps towards interoperability. If this team could provide a technical path that is easily implementable. Everyone of these people has been working with provenance data for a while. Can we come up with a way to make that interoperable. NASA has metadata harmonization efforts. 

* Address the problem in a realistic way recognizing the work of facilities with limited resources and different context, many of which have put a lot of effort into developing metadata. Recognition of the connections between metadata and PROV and How they align and complements current technologies.

* Leave the workshop with a concrete understanding of next steps. Ultimately program management will have to buy in, so having a formal recommendation (with citation) that we cite in future work would be useful.