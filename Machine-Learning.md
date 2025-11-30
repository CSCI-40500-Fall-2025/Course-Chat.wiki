## 1. Description

Our group queried a third-party model, specifically Google's generative AI Google Gemini `gemini-2.5-flash`. Configured with:
```js
const GEMINI_API_KEY = process.env.GEMINI_API_KEY;
const ai = new GoogleGenAI({ apiKey: GEMINI_API_KEY });
```
And ran using:
```js
const response = await ai.models.generateContent({
   model: "gemini-2.5-flash",
   contents: query,
});
```
The Generative AI was used when a user was in the chatroom page for 15 seconds. The user can click and use the summarizer. It Summarizes all messages in the chatroom, highlighting key information that was sent in messages, identifies who sent what and can identify when.

## 2. Integration

The AI model was integrated into the backend and the function calling it can be found in `backend/controllers/mlController.js`. The AI will generate a response when the URL is called. It is allowed the data of chat messages in the specified `courseId` parameter. Using this information and our prompt it generates a prompt which is then returned in the resulting json, which the frontend will use when displaying as `res.data.message`.

## 3. Challenges

The main challenge was finding an online generative AI that would not cost money and had a daily free token limit like Gemini (ran out of tokens in OpenAI). Additionally, a challenge was creating a good enough prompt to be able to get a good enough summary, that was pretty difficult.

## 4. Self Assessment

The component works pretty well and gets the job done. The summary is decent but could probably be made better with a better prompt. 

## 5. Future Plans

In the future, we could have allowed the user to have more interactions with the gemini AI. Maybe allow them to ask specific questions about the course or chat messages.