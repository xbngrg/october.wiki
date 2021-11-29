# Outline:
## 1. Introduction to the project and assignment
During the course of the seminar "New Digital Literacy - From GOFAI to ML" we discussed the emergence of machine learning (ML) from a theoretical standpoint that covered everything from its history to its application. The second focus of this seminar was the practical application of the discussed theory by development our own neural networks (NNs) using ML5 (Javascript). Both sides of this seminar were directed towards the development of an artistic project that makes use of machine learning. This report will cover the development process of the joint ML project by Şerban-Aurelian Gorga and Kadir Daniel Arslan.  

## 2. Inspirations and first ideas (conceptualizing) - which ideas were discarded, when, and why

During the seminar we independently began conceptualizing our projects while learning about the possibilities that ML offers as we practiced in the p5 web editor. After learning about each others initial ideas and discussing them in class we requested to collaborate on a shared project, which had been approved. At this point it is worth to note the working conditions for the majority of this project's development. We were located in different places and needed to consider the state of the COVID-19 pandemic. Under these circumstances we could only meet virtually to discuss our project and progress. In the beginning we needed to negotiate how to best collaborate from afar and with conflicting schedules. The solution presented itself in asynchronous work using GitHub and setting up an easily comparable work environment with Visual Studio Code. 

Next was the obvious question, how do we combine our thoughts and ideas to result in a coherent ML project? Originally, we had an idea for a project using p5 of creating an artificial intelligence (AI) to create an interactive user interface (UI), dubbed "p5aiui". Bringing our ideas together with the knowledge from the seminar we soon focused our attention on the potentials of image classification. Interactivity should remain as an integral feature but we realized early on that this would require a well trained machine learning (ML) algorithm to inform the possible interactions. This naturally lead to the conception of using simple, clearly defined shapes as the basis of user input. So the algorithm had to be trained on those specific shapes to reliably recognize them, and the user should be allowed to create their own shapes. These custom shapes (from the defined list the ML algorithm recognizes) were to be given characteristics that define the possible interactions with other shapes upon creation. This evolved into a sandbox concept where all user created shapes receive characteristics from the AI and then could interact with each other in a simulated physical space. 

Our initial outline for the project therefore involved:
1. a drawing feature for the user to input a custom shape;
2. a trained ML neural network to recognize the shape;
3. an algorithm for deriving shape characteristics based on the NN's output;
4. a simulation of physics which would animate the shapes to interact with each other in novel ways every time.

Even though parts 3. and 4. never came to fruition, the work on the drawing features and machine learning would constitute the fundamental building blocks of the final project.

## 3. Sandbox project: First prototype of drawing feature and shape classifier (circles, squares, triangles)

  ### 3.1 Development of drawing, encountered issues, and fixes  
  ### 3.2 Development of ML classification - including data set creation (Processing), training, testing, issues, and fixes, trigonometry

## 4. Final project development 
  ### 4.0 Inspiration
  ### 4.1 Salvaging the existing code - where did changes need to be made and what could be kept unaltered 
  ### 4.2 Altered drawing feature to accommodate leaves 
  ### 4.3 Creating the trees 
  ### 4.4 Re-training the model on leaves 
  ### 4.5 Naming the tree 

## 5. Limitations / Potential developments

## 6. Conclusion / Final notes 

## 7. Readme