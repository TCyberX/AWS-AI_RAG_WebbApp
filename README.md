
# Build a Web App for your RAG Chatbot

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-rag-webapp)

**Author:** Albert  
**Email:** tapcyberx@gmail.com

---

## Building a RAG Chatbot with a Web Interface

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_oiuhgiuh)

---

## Introducing Today's Project!

In this project, I will demonstrate how fully functional web app lets users chat with your chatbot and receive answers derived from your documents.

I'm doing this project to learn to keep improve in how RAG rather than running API calls, a web interface provides a sleek, easy, and beautiful way to use your chatbot. Just type in the chat and your chatbot will respond.





### Tools and concepts

Services I used were Amazon Bedrock, S3, Open Search Serverless, Github and used IAM for our access to the AWS environment over the SDK! Key concepts I learnt include difference between a three-tier web app and API.

### Project reflection

This project took me approximately 4h between studies taking notes. The most challenging part was understanding how the Code works and learned how to configure it. It was most rewarding to finally see how those complex terms get unified in one beautiful interface to chat with our chatbot.



I completed this project as part of finishing the RAG Bedrock chatbot series works. It was undoubtedly a phenomenal experience to observe and understand how a chatbot operates, and going through this process provided a remarkable opportunity to learn about the mechanics and capabilities of chatbot technology.

---

## Chatbot setup

I created a Knowledge Base to store and organize information, which is important because it allows for efficient retrieval that our chatbot needs for the web app

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_c1d2e3f4)

---

## Setting Up the API

To run the API, I had to install requirements such as FastAPI, boto3, Uvicorn, and Python-dotenv. These packages are essential for different parts of our web app. They are listed in requirements.txt, which also specifies each packageâ€™s dependencies.

A virtual environment helps me by to create a special folder that contains its own copy of the web app. We need it for this project because it's separate from the original code and everything is temporary.



![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_a8b9c0d1)

---

## Breaking down the API

In our web app, we need an API so different apps can communicate and interact with each other. Visually, it appears as lines of code in your backend. For example, allow messaging apps to send messages globally and help your weather app know the local temperature.



Digging deeper into the API code, the main tools we need to import are Boto3 (AWS SDK). These prebuilt tools enable our code to interact with AWS services storing files in S3 or accessing AI models in Bedrock without dealing with low-level details.



The environment variables we need to include the AWS Region, Knowledge_Base_Id, Moder_ARN Thise store them separately because potential attackers can use this information to steal Data.

My API uses the Python AWS SDK to connect our app to our AWS environment. The AWS CLI runs commands in the terminal, while the SDK is for integrating or building applications that interact with AWS.

Our API has two main routes: 1. The route which returns a welcome message 2. A special route for querying our Knowledge Base, i.e., ask the chatbot a question. In general, routes help us to separate our API's functionalities.

---

## Testing the API

When I visited the root endpoint, I saw the message "Welcome to your RAG chatbot API," confirming that all web app requirements were installed successfully.


![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_i6j7k8l9)

---

## Troubleshooting the API

### My second endpoint had errors!

To fix the Parameter Failed error, I had to stop the API and create a new .env file with the right value for this environment (AWS_REGION, KNOWLEDGE_BASE_ID AND MODEL_ ARN. Doing this helps to launch the API again with no ERROR and the right response.

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_s9t0u1v2)

---

## Running the Web App

The difference for the user is the visual experience: instead of typing a direct API endpoint URL in the browser, the user opens a web app link and sees a polished interface with a chat modal.

The web app can switch between RAG and direct AI model access. When I asked the same question, "What is nextwork?", directly to the AI model, it bypassed the Knowledge Base and failed to provide a proper answer.

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_v1w2x3y4)

---

## Breaking down the Web App

When a user sends a chat message throught the browser, FastAPI  serves the index.html template, whose JavaScript handles chat interactions. Sending a message triggers an API call to \Bedrock\query, where web_app.py processes the message using Bedrock, and the resulting response is returned to the JavaScript, which then displays it in the chat window.

'web_app.py extends the API by adding the ability to also load the app's frontend - this include the HTML file. To load these files,  it also needed to import more tools and load a new environment variable (model ID).

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/ai-rag-webapp_i5j6k7l8)

---

## Customizing the Frontend

I want to experiment with customizing the frontend because I want to personalize the web app. This is possible because as long as the API endpoints stay the same, index.html, the connection to the backend will still work i.e. chat responses.

---

---

