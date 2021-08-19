# **Modular DBpedia Chatbot** <br>
**Student**: Jayesh Desai <br>
**Mentors**: Andreas Both, Alexander Perevalov, Ram G Athreya, Ricardo Usbeck <br>
**Proposal**: [Google Summer of Code program](https://summerofcode.withgoogle.com/projects/#5922382260207616) <br> <br>
[Final Application](https://tacoaccounttest.github.io/) <br> 
**Please note all code/commits created in this repository were part of GSoC 2021. Please find the full commit list** [here](https://github.com/dbpedia/chatbot-ng/commits/main) <br>
Please find [more information in the DBpedia forum](https://forum.dbpedia.org/t/modular-dbpedia-chatbot-gsoc-2021/953) and in the [blog of the project for more detailed information.](https://jayeshdesai4520.github.io/DBpedia-GSoC-2021/about) <br>
If you want to setup this project you can follow the Instruction given in [README.md](https://github.com/jayeshdesai4520/chatbot-ng-internal/blob/main/README.md) file

# Quick Links
- [Qanary Framework](https://github.com/WDAqua/Qanary)
- [Question Answer Components](https://github.com/WDAqua/Qanary-question-answering-components)


# Project Description
The Modern DBpedia chatbot with the functionality of the Qanary framework including its plug-and-play components and their optimization with additional features like create profiles, Rdf visualization, and others command like add components, etc. <br>
Qanary is a methodology that allows to create, share and use components for Question Answering systems in an open ecosystem. It is part of the WDAqua research project which addresses the whole pipeline of question answering: <br>
(1) understand a spoken question <br>
(2) analyze the question’s text <br>
(3) find data to answer the question <br>
(4) present the answer(s).




# Simple Conversational Flow 
```
User - Hi  
Bot -  Greetings! I am the DBpedia bot, How can I assist?  
User - Show local list of components  
Bot - Currently, active components are NED-DBpediaSpotlight,QueryBuilderSimpleRealNameOfSuperHero,SparqlExecuter,OpenTapiocaNED,BirthDataQueryBuilder,WikidataQueryExecuter  
User - What is the real name of Batman?   
Bot- resource:http://dbpedia.org/resource/Batman answer: Bruce Wayne label: Batman  
```
# How it works
Let us take the question “What is the real name of Superman?” as running example. <br /> To ask this question to chatbot first you need to turn on following components  <br /> NED-DBpediaSpotlight,QueryBuilderSimpleRealNameOfSuperHero,SparqlExecuter
<br />
So basically, components play an important role here before asking any question you need to turn on component according to the question (To make it run remember the component list must be in order) 
<br />
If you want to learn more about Qanary Question Answering components There are around 30+ [Components](https://github.com/WDAqua/Qanary-question-answering-components) Integrated into Qanary. or you can simply ask "list of active Qanary components" to get the list of the available component to use.<br />

<img src="https://imgur.com/CQALTWn.png"> 



# Screenshots
<img src="https://imgur.com/QJpa8Yz.png"> 

<img src="https://imgur.com/8pbJb6T.png"> 
<img src="https://imgur.com/qgl819f.png"> 
<img src="https://imgur.com/wxUP4JU.png"> 

# Graph Visualization
To understand more about how the Qanary system is working you can check out the graph using the below command  <br />
Click on this [link](https://webengineering.ins.hs-anhalt.de:41022/visualize/example) to see the demo graph.  <br />

```
User - Where and when was Ada Lovelace born?
Bot - personLabel:Ada Lovelace birthplaceLabel:London birthdate:1815-12-10T00:00:00Z
User - show rdf graph
Bot - Go to this link to see RDF Visualization - https://rdfgraphvisualizations.herokuapp.com/visualize/example
```

<img src="https://imgur.com/6J0nPv3.png"> 

# List of some main intents
This section is divided into four types
- Basic information
- Configuration and internal information
- Ask a KB-related question
- Profile related Intents

Template for the examples is below <br>
Example command <br>
Intent name <br>
Outcome <br>

## Basic information <br>
Here is some of the basic information regarding chatbot and also this chatbot includes the use of Dialogflow smalltalks <br>

Hello <br>
[Default Welcome Intent] <br>
Greetings! I am the DBpedia bot, How can I assist? <br>

what can I do? <br>
[Help_Intent] <br>
Currently, You can ask me about what is DBpedia? or how to contribute to DBpedia? <br>

What is DBpedia? <br>
[DBpedia_Info] <br>
DBpedia is a crowd-sourced community effort to extract structured information from Wikipedia and make this information available on the Web. <br>

How to contribute? <br>
[DBpedia_Contribute] <br>
There are multiple ways to contribute to DBpedia You can: 1 - Look at open issues if you want to contribute to the codebase 2 - Improve Documentation 3 - Join the discussion on upcoming features, releases, and issues <br>


## Configuration and internal information <br>
This part is all about configurations like how to add components, remove components, etc
### (de-)activate components <br>

Add sparql executer: <br>
[Activate_component_intent] <br>
succesfully Added SparqlExecuter you can add more components by saying Add and then name of the component. <br>

Remove sparql executer: <br> 
[Deactivate_component_intent] <br>
succesfully removed SparqlExecuter from components list <br>

Reset component list (it adds default components and deletes all the components which are not part of default components): <br>
[reset_list_of_components] <br>
Components list are now empty <br>

Delete all components: <br>
[Empty component list] <br>
Components list are now empty <br>

Show components containing r: <br>
[Component_startwith_Intent] <br>
Components starting with r are ReMatch,RelNliodRel,RelationLinker2...... <br>
 
### Get information about the current Qanary pipeline configuration <br>

Tell me an order of components list: <br>
[show_component_list] <br>
currently, active components are SparqlExecuter,QueryBuilder <br>

## Ask a KB-related question (handed via Webhook to the Qanary backend) <br>

What is the real name of hulk?: <br>
[fallback] <br>
resource:http://dbpedia.org/resource/Hulk answer:Robert Bruce Banner label:Hulk <br>

## Profile related Intents <br>

Create sport profile: <br>
[Create profile intent] <br>
cricket Profile added successfully. Now to use this profile you can say start cricket to activate the profile. <br>

Activate query builder to sport : <br>
[Add components to profile] <br>
Successfully Added QueryBuilder to cricket you can add more components by saying Add and then name of the component. <br>

Deactivate query builder from sport : <br>
[Remove component from profile] <br>
Successfully removed QueryBuilder from the components list of cricket. <br>

Start sport : <br>
[Activate profile component] <br>
sport Activated Successfully to know about active components use command 'list of active components'. <br>

To add default components use the command:  <br>
start default component <br>
default component Activated Successfully to know about active components use command 'list of active components'. <be>

To see a list of components of a specific profile:  <br>
show components of sport <br>
Component information from profile <br>
sport contains QueryBuilder <br>

# Tools and Technologies
- DialogFlow
- Node js
- Python
- SPARQL








