Beginning with Checkit. 
- Based on learning outcomes (which can be referenced)

To connect courses there needs to be connections between the learning objectives of courses. 
- Is there a database of these things?
- Every learning objective needs a homepage!

Here is a folder from the grading conference: https://drive.google.com/drive/folders/1GNSqfOb0LZS6BeAuc1tqPDZWKkPk11KT?usp=drive_link

https://jaredholshouser.github.io/collegealgebra/#/bank/AL1/1/

https://github.com/JaredHolshouser/collegealgebra is the repo

How to build an example: 
- We will start with an example in Calculus.

### Structure 

Sort options by math area

Need a node naming convention
- Course Level, Book, Chapter, example, abbreviation for objective

Need kinds of dependencies
- Needed
- Possible 
- Bidirectional 
- Indirect
Should the dependencies have dependencies?

How should we balance alternative, but sufficient learning objectives?
Solution: Intermediary nodes between dependent concepts (learning objectives)

Need profile photos for every objective

### View
Some nodes should be weighted more strongly so that we have important backlinks and do not get overwhelmed.
Levels that reveal connections. More connections reveal paths at higher levels.
Include tagged exercises along with objectives.

### Assessment 
 
How should we capture different levels of understanding?
- Many levels exist for each concept.
- Maybe it can be subverted by the learning objective itself

What problems should relate to what concepts, how should we design relevant problems? 

https://github.com/CuratedCourses/standards is an example from CuratedCourses, using GitHub and YAML.

Here are some scraped calculus 1 outcomes: 
https://gist.github.com/kisonecat/0273d1c935fbced671f2f701cff43cf0

And some for college algebra:
https://gist.github.com/eszmw/cb909bcf5808d50aa68a9f3fabe4f7bd

Here's the rest of the outcomes from the grading-conference with snake_case ids:
https://github.com/CuratedCourses/standards/tree/master/scraped-outcomes

Here is a list from Robert Talbert:
https://gist.github.com/RobertTalbert/de9ed0f3bfbb8db168fdee30ccc42ecb


IUSE DCL

- 
 https://www.nsf.gov/pubs/2024/nsf24026/nsf24026.jsp?WT.mc_ev=click&WT.mc_id=&utm_medium=email&utm_source=govdelivery

# Use cases
-	New instructor/Novice instructor resource for course building
-	Course Design
-	Course Transfer Request Equivalency
-	Tutor and TA for specific topic tracing
-	Placement
-	Just in time content support
-	Instructor led
-	Student led
-	Specification-based grading
-	Exploring/trying new pedagogies
-	Material promotion (books, activities, other materials)
-	Online homework system 
-	Online/offline placement
-	Educational research
     -	Knowledge tracing
     -	Standard learning objective use
     -	Content transfer/student retention of knowledge
-	Cross-disciplinary knowledge
-	Program assessment
-	Cross-resource linking
-	Professional Development 
     - 	Preparing teaching assistants
     - 	Support for ambitious teaching practices

# Sketch of UI

-	‘google analytics’ for engaging with mathematical concepts
-	As people work with topics, data is reported back (via javascript?) from knowl or other unit use tagged with framework
-	Pretext people put content in book
-	Pretext tech as reporting code that consolidates usage info using a common framework and in a common database
-	Resource handoff recorded and used to foster additional resource sharing
-	Computer ‘gamification’ to infer associations of concepts – played by experts for A/B testing
-	A->B, B->A, A!<->B, A<->B
-	Relational database to house framework: learning objectives and relationships, hierarchy, dependence, support, etc.
-	Textbook is a lens/guide – can start from this
-	Select Learning Outcomes,
     -	Autogenerate dependencies
     -	Autogenerate resources
-	LO homepages
<img width="234" alt="image" src="https://github.com/aim-cyber-workshop-2023/.github/assets/30291001/684d7bd9-0d73-457d-b159-33f797c2720c">

-	Textbook ‘homepage’
<img width="179" alt="image" src="https://github.com/aim-cyber-workshop-2023/.github/assets/30291001/b7fab22f-3fc1-46e0-8c54-b3b79dd5ca5f">

-	Tool homepage 
     -	Matlab notebooks
     -	Python? SciPy? Jupyter? Sage?

 



# Style Guide

### IDs
-	Short
-	Human readable
-	Communicates subject area and skill/concept in some way
-	verb_
-	unique
-	standard list of abbreviations (calc, deriv, sqrt, obj, mvt, etc.)-

### LOs
-	No gerunds
-	Start with a verb
     -	David Farmer’s verbs
-	No first person/no second person
-	“The student will be able to…” should make sense with the LO text
-	Stored with lowercase start
-	Single phrase at most, no period end
-	Assessable/measurable 


### Chapter/Module

- Course

### Keys
-	UUID

