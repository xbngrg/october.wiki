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
We began working asychonously on our outlined sandbox concept with regular digital meetings to discuss the next steps and progress so far. The following section will cover the relevant steps during this stage of development. 
  ### 3.1 Development of drawing, encountered issues, and fixes  
The implementation of a canvas for drawing seemed like a good place to start. It was and remains a central part of the project as well as being a relativly simple feature to code. The process of programming the canvas functions served the additional purpose of introducing us to the logic of javascript. By experimenting with how we could make drawing work elegantly we got used to working with javascript and our shared workflow. Even so, a canvas with the ability to draw proved more complex than we at first anticipated. [drawing in straight lines or free, extra buttons, clearing the screen, saving the image, etc.]
  ### 3.2 Development of ML classification - including data set creation (Processing), training, testing, issues, and fixes, trigonometry
Image classification through a ML algorithm was the next major feature we wanted to implement early on. This was paramount to testing the efficacy of the code related to creating a training data set, the interaction with the drawing feature, and experimenting with our options in using the results. Here our knowledge from the seminar session and further consulting of Daniel Shiffman's videos on ML were a significant part of succesfully implementing ML into our project. The neccessary code for this was soon in place but training it became the challenging focus of our attention. We had drawn up a long list of possible shapes for the sandbox, most of which would never be implemented. Thinking of easily recognizable and distinct shapes we landed on circles, squares, and triangles as the inital three. A data set for training the ML algorithm could not contain hundreds of identical triangles though, so we took to randomizing the shapes parameters to automatically create varied shapes while still falling into the clear categories. This functionality in particular was at once critically important and surpsingly difficult. Apart from the refresher in trigonometry we needed it also required a solid understanding of javascrip to run smoothly in full automation. Our goal was the creation and saving of a complete ordered data set for training. [use of processing, issues encountered with saving images separately, reasonable parameters for size, running through every shape, etc.]
  ### 3.3 Structure 
As the project quickly grew in size and complexity we had to reconsider our organisational structure. Splitting larger files apart and renaming them to more accuartely reflect their role and function contained was inevitable. These early stages saw multiple restructurings during the iterative process that eventually resulted in the file structure that remained somewhat consistent for the rest of development, barring the additional files and folders that were to be added to this fundamental structure.

## 4. Final project development 
This segment reviews the reworking of the initial concept outlined above into what would become the final project.
  ### 4.0 Inspiration
After a substantial amount of time working on this project asynchonously we had made good progress but were still a long way from the program we envisioned. More details and neccessary or interesting adjustements and additions kept piling up until we had to face that the scope had grown too big. Being able to meet in person for the first since the beginning of this project in reconvened on how to proceed. The work that had gone into it so far should not be in vain but we had to reorientate ourselves towards a more achievable goal that can make use of our existing code. Taking inspiration from the changing seasons we came up with what would be called the "october" idea. The intricate system of charcteristics for the shapes to interact with each other was scrapped in favor of a more direct translation of the image classifications' result. Drawing would remain as the user input but instead of abstract shapes they were to draw a leaf. A newly trained ML image classification algorithm would then recognize the drawing as a specific type of leaf. Depending on the type a tree was to be generated uniquely adorned by the user's leaves. This new concept would create more relatable pieces of algorithmic art than the previous concept while also limiting the scope of work to be done so a finished program can be produced. Additional features to this were discussed by a lesson learned made us focus on the core of this reimagined concept. Nonethless, some of these ideas like randmoized names for each tree and the ability to save the resulting image made it into the final version after all.
  ### 4.1 Salvaging the existing code - where did changes need to be made and what could be kept unaltered 

  ### 4.2 Altered drawing feature to accommodate leaves 

  ### 4.3 Creating the trees 

  ### 4.4 Re-training the model on leaves 

  ### 4.5 Naming the tree 

## 5. Limitations / Potential developments

## 6. Conclusion / Final notes 

## 7. Readme