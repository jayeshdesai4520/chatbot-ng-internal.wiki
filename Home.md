# **Modular DBpedia Chatbot** <br>
**Student**: Jayesh Desai <br>
**Mentors**: Andreas Both, Alexander Perevalov, Ram G Athreya, Ricardo Usbeck <br>
**Proposal**: [Google Summer of Code program](https://summerofcode.withgoogle.com/projects/#5922382260207616) <br> <br>
[Final Application](https://tacoaccounttest.github.io/) <br> 
**Please note all code/commits created in this repository were part of GSoC 2021. Please find the full commit list** [here](https://github.com/dbpedia/chatbot-ng/commits/main) <br>
Please find [more information in the DBpedia forum](https://forum.dbpedia.org/t/modular-dbpedia-chatbot-gsoc-2021/953) and in the [blog of the project](https://jayeshdesai4520.github.io/DBpedia-GSoC-2021/about) <br>
If you want to setup this project you can follow the Instruction given in [README.md](https://github.com/jayeshdesai4520/chatbot-ng-internal/blob/main/README.md) file

# Quick Links
- [Qanary Framework](https://github.com/WDAqua/Qanary)
- [Question Answer Components](https://github.com/WDAqua/Qanary-question-answering-components)


# Project Description
DBpedia Chatbot is made in Dialogflow it offers features of the Qanary framework and additional features like create profiles, Rdf visualization, and others command like add components, etc.




# Simple Conversational Flow - 

User - Hi <br>
Bot -  Greetings! I am the DBpedia bot, How can I assist? <br>
User - Show local list of components <br>
Bot - Currently, active components are NED-DBpediaSpotlight,QueryBuilderSimpleRealNameOfSuperHero,SparqlExecuter,OpenTapiocaNED,BirthDataQueryBuilder,WikidataQueryExecuter
User - What is the real name of Batman?  <br>
Bot- resource:http://dbpedia.org/resource/Batman answer: Bruce Wayne label: Batman  <br>

# How it works:

<img src="https://imgur.com/CQALTWn.png"> 

# Graph Visualization
<img src="https://imgur.com/6J0nPv3.png"> 

# Screenshots
<img src="https://imgur.com/QJpa8Yz.png"> 

<img src="https://imgur.com/8pbJb6T.png"> 
<img src="https://imgur.com/qgl819f.png"> 
<img src="https://imgur.com/wxUP4JU.png"> 

# List of some main intents

Template - <br>
Example command <br>
Intent name <br>
Outcome <br>

#### Basic information: <br>

hello: <br>
[Default Welcome Intent] <br>
Greetings! I am the DBpedia bot, How can I assist? <br>

what can I do: <br>
[Help_Intent] <br>
Currently, You can ask me about what is DBpedia? or how to contribute to DBpedia? <br>

what is DBpedia: <br>
[DBpedia_Info] <br>
DBpedia is a crowd-sourced community effort to extract structured information from Wikipedia and make this information available on the Web. <br>

how to contribute: <br>
[DBpedia_Contribute] <br>
There are multiple ways to contribute to DBpedia You can: 1 - Look at open issues if you want to contribute to the codebase 2 - Improve Documentation 3 - Join the discussion on upcoming features, releases, and issues <br>

#### Configuration and internal information: <br>

##### (de-)activate components (this status needs to be stored): <br>

Add sparql executer: <br>
[Activate_component_intent] <br>
succesfully Added SparqlExecuter you can add more components by saying Add and then name of the component. <br>

Remove sparql executer: <br> 
[Deactivate_component_intent] <br>
succesfully removed SparqlExecuter from components list <br>

reset component list: <br>
[reset_list_of_components] <br>
Components list are now empty <br>

show components containing r: <br>
[Component_startwith_Intent] <br>
Components starting with r are ReMatch,RelNliodRel,RelationLinker2...... <br>
  
##### Get information about the current Qanary pipeline configuration: <br>

tell me an order of components list: <br>
[show_component_list] <br>
currently, active components are SparqlExecuter,QueryBuilder <br>

#### Ask a KB-related question (handed via Webhook to the Qanary backend): <br>

What is the real name of hulk?: <br>
[fallback] <br>
resource:http://dbpedia.org/resource/Hulk answer:Robert Bruce Banner label:Hulk <br>

#### Profile related Intents <br>

create sport profile: <br>
[Create profile intent] <br>
cricket Profile added successfully. Now to use this profile you can say start cricket to activate the profile. <br>

activate query builder to sport : <br>
[Add components to profile] <br>
Successfully Added QueryBuilder to cricket you can add more components by saying Add and then name of the component. <br>

deactivate query builder from sport : <br>
[Remove component from profile] <br>
Successfully removed QueryBuilder from the components list of cricket. <br>

start sport : <br>
[Activate profile component] <br>
sport Activated Successfully to know about active components use command 'list of active components'. <br>

to add default components use the command:  <br>
start default component <br>
default component Activated Successfully to know about active components use command 'list of active components'. <be>

to see a list of components of a specific profile:  <br>
show components of sport <br>
Component information from profile <br>
sport contains QueryBuilder <br>

# Tools and Technologies
- DialogFlow
- Node js
- Python
- SPARQL








