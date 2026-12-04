# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.

Procedure:
1.	Define the Scenario and Use Case:
Scenario:
The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.
Target Audience:
Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

Main Objectives:

•	Improve production efficiency by 30%.
•	Minimize machinery downtime with predictive maintenance.
•	Enable real-time monitoring and remote control of manufacturing systems.
•	Reduce energy consumption by optimizing processes.
 
2.	Identify Prompt Patterns for Each Design Aspect:
Idea Generation Prompts:

Comparative Analysis Prompt
Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.
•	"Compare and contrast deep learning and machine learning."
•	"How do renewable and non-renewable energy sources differ?"

Experiential Perspective Prompt:
> 	“As a software engineer, what are the benefits of using cloud computing in your projects?”
>  “From a student’s perspective, describe the challenges of online learning.”

Everyday Functioning Prompts:
*	  “Describe the role of machine learning in everyday apps like YouTube or Netflix."
*	 	“How is encryption used in daily life when sending WhatsApp messages?”

Universal Prompt Structures:
^ 	“Explain [concept] in simple terms with an example.”
^  “Explain the process of [task] step by step.”

Prompt Size Limitations:
&  	“Translate this 5000-word essay into Tamil.”
→ Manageable chunks: “Translate the first 1000 words into Tamil, then continue.”
&  “Give me 50 examples of AI applications.”
→ Adjust for size: “Give me 10 AI applications at a time.”
# Output:
Prompt:   explain the following prompt techniques with proper examples and images Zero-shot Prompting.• Few-shot Prompting - Chain of Thought - Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

<img width="795" height="527" alt="image" src="https://github.com/user-attachments/assets/e27a4d27-9c55-4ed1-a679-b498c256703d" />

Introduction

Prompt engineering is the process of designing and giving clear instructions to Artificial Intelligence (AI) tools to obtain accurate, relevant, and meaningful responses.

Different prompting techniques are used to improve the quality of AI-generated answers. Each technique has a different way of guiding the AI model to perform a task.

The following are seven important prompt engineering techniques:
1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain of Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

   1. Zero-shot Prompting
   
Definition:

Zero-shot prompting is a technique in which we ask an AI model to perform a task without providing any examples. The AI understands the instruction and generates an answer using its existing knowledge.

Example:

Prompt:

"Explain what renewable energy is in simple words."

AI Output:

Renewable energy is energy obtained from natural sources such as sunlight, wind, and water. These sources are naturally replenished and can be used repeatedly.

Applications:
- Answering general knowledge questions.
- Translating languages.
- Summarizing paragraphs.
- Generating simple explanations.
- 
  Advantages: It is simple, saves time, and does not require example inputs.
  
2. Few-shot Prompting
   
Definition:

Few-shot prompting is a technique in which we provide a few examples to the AI model before asking it to perform a task. These examples help the AI understand the expected format and pattern of the answer.

Example:

Prompt:

Translate the following English words into French.
- Hello → Bonjour
- Good Morning → Bonjour
- Thank You → ?
AI Output:

Thank You → Merci.

Applications:
- Language translation.
- Text classification.
- Sentiment analysis.
- Formatting information.

Advantages: It helps the AI understand the required pattern and produces more consistent results.

3. Chain of Thought Prompting
   
Definition:

Chain of Thought (CoT) prompting is a technique that encourages an AI model to solve a problem through intermediate reasoning steps before providing the final answer.

It is especially useful for mathematical problems, logical reasoning, and problem-solving tasks.

Example:

Prompt:

"A box contains 5 apples. You eat 2 apples. How many apples are left? Explain the steps."

AI Output:

Step 1: Initially, there are 5 apples.

Step 2: You eat 2 apples.

Step 3: Subtract 2 from 5.

Step 4: 5 − 2 = 3.

Final Answer: 3 apples are left.

Applications:
- Mathematical calculations.
- Logical reasoning.
- Scientific problem-solving.
- Educational question answering.

  Advantages: It helps organize complex problems into smaller and easier steps.
  
4. Persona Pattern
   
Definition:

Persona Pattern is a prompting technique in which we assign a specific role or personality to the AI model. The AI responds according to the assigned role, knowledge, and communication style.

Example:

Prompt:

"Act as an experienced science teacher. Explain the working principle of solar panels to a school student in simple words."

AI Output:

Solar panels convert sunlight into electrical energy using photovoltaic cells. When sunlight falls on these cells, they generate electricity that can be used to operate electrical devices.

Applications:
- Educational tutoring.
- Technical explanations.
- Customer support.
- Career guidance.
- Content writing.

  Advantages: It provides role-based answers and makes the responses suitable for different users and situations.
  
5. Reverse Prompting
   
Definition:

Reverse prompting is a technique in which we provide an expected answer, result, or output to the AI and ask it to generate a suitable question or prompt that could produce that result.

In simple words, instead of asking AI for an answer, we give the answer and ask AI to create the question.

Example:

Prompt:

"Generate a suitable question for the following answer: Photosynthesis is the process by which green plants prepare their food using sunlight, water, and carbon dioxide."

AI Output:

"What is photosynthesis? Explain the process by which green plants prepare their food."

Applications:
- Creating quiz questions.
- Preparing examination questions.
- Generating prompts from sample outputs.
- Developing educational materials.

  Advantages: It helps generate relevant questions, supports learning, and makes educational content creation easier.
  
6. Graph Prompting
   
Definition:

Graph prompting is a technique in which graphs, charts, or visual data are provided to an AI model to analyze information, identify patterns, and explain relationships between different values.

It helps AI understand numerical information and present meaningful observations.

Example:

Prompt:

"Analyze the following bar graph showing the sales of a company from 2021 to 2024. Explain the trend and identify the year with the highest sales."

<img width="982" height="546" alt="image" src="https://github.com/user-attachments/assets/5e19489a-4dbc-4a82-a2c2-8df1e045e3ce" />

AI Output:

The graph shows that company sales increased steadily from 2021 to 2024. The highest sales were recorded in 2024. This indicates continuous business growth.

Applications:
- Business data analysis.
- Comparing numerical values.
- Identifying trends and patterns.
- Scientific data interpretation.
- Performance analysis.
  
Advantages: It helps understand complex data visually and makes comparisons easier.

7. Active Prompting
   
Definition:

Active prompting is a technique in which the AI model asks the user for additional information or clarification before generating the final response. It helps the AI understand the user's exact requirements.

The AI can interact with the user by asking questions and improving its response based on the answers.

Example:

Prompt:

"I want to prepare a study timetable. Ask me the necessary questions before creating it."

AI Interaction:

AI: How many hours can you study per day?

User: 4 hours.

AI: Which subjects do you want to study?

User: Mathematics, Physics, and Chemistry.

AI: When are your examinations?

User: Next month.

AI Output:

Based on your answers, here is a study timetable that covers all three subjects with suitable revision time.

Applications:
- Personalized learning.
- Study timetable preparation.
- Customer support.
- Project planning.
- Personalized recommendations.

Advantages: It improves communication, reduces misunderstandings, and provides personalized answers.

Comparison of Prompt Engineering Techniques
```
Technique	                   Main purpose	                                Example use
Zero-shot	                  No examples are provided	                     Explain a concept
Few-shot	                   Provides a few examples	                      Language translation
Chain of Thought	           Step-by-step problem solving	                 Mathematics
Persona Pattern	            Assigns a specific role	                      AI teacher
Reverse Prompting	          Generates questions from answers	             Quiz preparation
Graph Prompting	            Analyzes visual data	                         Sales analysis
Active Prompting           	Asks for additional information	              Study timetable
```

Conclusion
Prompt engineering techniques help us communicate effectively with AI models and obtain better results. Zero-shot and few-shot prompting are useful for general tasks, while Chain of Thought helps solve complex problems. Persona Pattern provides role-based responses, Reverse Prompting generates questions from answers, Graph Prompting helps analyze visual data, and Active Prompting collects additional information from users. These techniques make AI tools more useful, interactive, and effective in education, business, and everyday applications.

# Result: The various types of Prompts are executed successfully with generated the report.
