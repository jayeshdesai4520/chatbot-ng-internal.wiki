**Modular DBpedia Chatbot** <br>
**Student**: Jayesh Desai <br>
**Mentors**: Andreas Both, Alexander Perevalov, Ram G Athreya, Ricardo Usbeck <br>
**Proposal**: [Google Summer of Code program](https://summerofcode.withgoogle.com/projects/#5922382260207616) <br>
[Final Application](https://tacoaccounttest.github.io/) <br> 
**Please note all code/commits created in this repository were part of GSoC 2021. Please find the full commit list** [here](https://github.com/dbpedia/chatbot-ng/commits/main)


Here are some testing Instruction


### Conversational Flow - 

Add component <br>
User - add ner dbpedia spotlight <br>
Bot -  successfully Added NER-DBpediaSpotlight you can add more components by saying Add and then name of the component<br> 

Remove component <br>
User - remove ner dbpedia spotlight <br>
Bot - successfully removed "NER-DBpediaSpotlight" from components list <br> 

Check your local component list <br>
User - tell me a list of active components <br>
Bot - currently, active components are NED-DBpediaSpotlight,QueryBuilderSimpleRealNam.....<br> 

Get live Qanary components <br>
User - list of active qanary components <br>
Bot - Total Active components are 55 and components are "coronabot-named-entity-recognition-location-de","SparqlExecuter","TagmeNED","MeaningCloud","NED-DBpediaSpotlight","coronabot-question-classification","QAnswerQueryBuilderAndExecutor","NERD-LuceneLinker","coronabot-missing-information","Dandelion","NER-FOX","WikidataQueryExecute.................<br> 


Ask questions <br>
User - What is the real name of Superman? <br>
Bot - resource:http://dbpedia.org/resource/Superman answer:Kal-El (birth name) label:Superman <br> 

Reset local component list  <br>
User - reset all of the components <br>
Bot -  Components list are now empty <br> 



### List of some main intents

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






