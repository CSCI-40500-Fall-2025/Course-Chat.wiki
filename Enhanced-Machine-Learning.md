## Completed task #1.

## Description

This enhanced version of our ML component uses our summarizer to _take action on behalf of the user_ by using the generated summary in order to create a placeholder text message as a user would based on the information in the summary. This is our new prompt:

```js
const query = `Using the following messages data output a summary. \n \ 
    The data will start on the next line and will be a json object. Ignore all data besides sender.username and the content for each json object. You are summarizing for the course ${courseCode}, titled ${courseTitle}, with a status of ${courseStatus}. In the summary mention the course information.
     You are summarizing content from a course group chat. Summarize the content from each object and specify who sent what content when summarizing. DO NOT just list out who said what but instead just give a paragraph summary, keeping it short. Additionally, include key details on the course, assignments, projects, or any coursework for the course in the summary. Make the summary flow.  
     Additionally, also create a message a user would write based on the summary in around 1-2 sentences mainly asking a question or for clarification. Return your answer ONLY in valid JSON with the structure, DO NOT INCLUDE ANY BACKTICKS (\`) or the word JSON JUST ONLY OUTPUT in the structure:
     
     {
      "summary": "...",
      "placeholderMessage": "..."
     }
     Here is the data: \n \
        ${messages}
    `;
```

## How it Differs
The previous deliverable just used the messages in our DB in order to create a summary for the user to view. This enhanced deliverable additionally creates a placeholder message using the summary. This placeholder message is then put in the input section of the message using an AI like type writing transition.

## Integration

Integration was similar to the previous deliverable. After modifying the prompt to return in a JSON format and additionally return the placeholder, we then added an animation in order to display the message in the input section where users type their message. The only challenges were concerning making the AI output in valid JSON without including backticks (\`) and JSON.

## Permalinks

Prompt: [Link](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/35ffc19a0d66062de6250fecece8622af8ff6f05/backend/controllers/mlController.js#L31)

Front-end Integration (Setting NewMessage): [Link](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/35ffc19a0d66062de6250fecece8622af8ff6f05/web-frontend/src/pages/CourseChatPage.tsx#L126)
