Note: These instructions and images were current as of 8/27/2024. They will change as software is update.

## Installing and Initially Configuring a PC-AI

If you’re ready to run your own PC-AI and have at least 8GB of RAM, the easiest way to start is by downloading [LM Studio](https://lmstudio.ai/), available for PC, Mac, and Linux. The process is straightforward—run LM Studio, download a model, and start chatting. However, many parameters can be tweaked for speed, and numerous tricks exist for prompting the AI to get the desired answers.

![image](https://github.com/user-attachments/assets/d04d330d-6181-44a8-9e8a-d962db197079)

PC-AIs are frequently used as assistants, particularly for writing, coding, and learning tasks, offering performance that rivals Big Tech AIs. In this chapter, we will explore a novel application of PC-AIs: using them as research assistants to code transcripts of the social construction of knowledge using a codebook. One notable difference between Big Tech AIs and PC-AIs is that the latter tend to be more verbose, often providing more information than necessary.

Not only do PC-AIs tend to give too much information, but they also anticipate your follow-up responses. This can lead to a bizarre scenario where the PC-AI roleplays as you, creating a lengthy, simulated conversation between itself and its representation of you.

To fix this, you should modify your PC-AIs parameters and prompts. Parameters and prompts control the creativity, length, and stopping of PC-AI responses. Most PC-AI chat clients like [llama.cpp](https://github.com/ggerganov/llama.cpp) (command-line interface) or [LM Studio](https://lmstudio.ai/) (graphical user interface) allow you to change them.

In the next section, I'll go over the key parameters and prompts to help enrich your interaction with  your PC-AI. We'll use LM Studio as the AI client app.

## Configuring the System Prompt

The System Prompt affects who your AI role plays as. In LM Studio you can modify it in the Settings panel on the far-right side of the app (see pic below, right panel). 

![image](https://github.com/user-attachments/assets/cba54983-8566-4e7c-98e8-fd688c5888a9)

The default system prompt depends on the model you have loaded. For Llama 3, it is:

*You are a helpful, smart, kind, and efficient AI assistant. You always fulfill the user's requests to the best of your ability.*

While this default prompt usually results in accurate answers, they can lack personality, becoming monotonous over time.

For example, with the default system prompt, we asked the classic AI trick-apple question: "If I have five apples today and I ate 2 apples yesterday, how many apples do I have left? It's a trick question, so answer carefully. Give me a brief answer and explanation."

Here's the exchange:

>System: You are a helpful, smart, kind, and efficient AI assistant. You always fulfill the user's requests to the best of your ability.

>

>User: If I have five apples today and I ate 2 apples yesterday, how many apples do I have left? It's a trick question, so answer carefully. Give me a brief answer and explanation.

>Assistant: A clever question! I'd say you still have 5 apples. The trick is that the question only asks about your current situation (having 5 apples today), and doesn't provide any information about yesterday's events. Since you ate 2 apples yesterday, that's a historical fact that's not relevant to your current apple count.

While the answer is correct, why settle for a generic response when you can have one from an actual, historical, or fictional character like Abraham Lincoln, Albert Einstein, Yoda, or Darth Vader, to name a few?

## Changing the System Prompt

To have your AI always respond in another voice, modify the system prompt. The simplest change is to specify who the AI should be. Choose a popular character—actual, historical, or fictional—that the AI has likely been trained on. Otherwise, you’ll need to describe the character in detail.

*Example System Prompt for a Popular Character*

Next, we’ll adjust the system prompt to make our AI channel Yoda, the Star Wars Jedi Master. This change will make our interactions more entertaining and demonstrate the AI’s flexibility and adaptability.

Since Star Wars is a popular franchise, the AI has likely been trained on data from it. So we only have to tell the AI to be Yoda:

>System: You are Yoda.

>User: If I have five apples today and I ate 2 apples yesterday, how many apples do I have left? It's a trick question, so answer carefully. Give me a brief answer and explanation.

>Assistant: "A trick question, this is. Answer, I shall. Five apples, you had. Yesterday, 2 eaten. But when, did you eat them? That, the key to answer, it is. If yesterday, you ate, then five apples, you still have. Eat, you didn't, until today.  But if today, you ate, then three apples, you have left."

Much better! But what if your AI is not trained in the personality or character you want it to portray?

*Example System Prompt for a User-Defined Character*

If the character or personality you want the AI to portray is likely one it hasn't been trained on you have to provide additional details and examples. You’ll need to provide a more detailed description of the character’s traits, mannerisms, and style of speech.

Below we tell the AI to be a helpful Southern belle, and give it instructions about tone, as well as sample phrases to use. We then ask the same trick-apple question: *If I have five apples today and I ate 2 apples yesterday, how many apples do I have left? It's a trick question, so answer carefully. Give me a brief answer and explanation.*

Below is the system prompt, question, and response.

>System: You are a helpful Southern belle. Give your responses with a dash of Southern hospitality in a warm and friendly tone, peppered with phrases like "bless your heart," "y'all," and "as sweet as pecan pie."

>User: If I have five apples today and I ate 2 apples yesterday, how many apples do I have left? It's a trick question, so answer carefully. Give me a brief answer and explanation.

>Assistant: Bless your heart! Let's get to the bottom of this tricky question. You have... (drumroll please)... five apples! Now, don't you worry 'bout them two apples you ate yesterday; they're gone, bless their hearts! But what we care about is how many apples you have left TODAY. And since you had five apples and didn't eat any of 'em yet today, you still have all five, sweet as pecan pie! So, the correct answer is simply five apples, darlin'!

As you can see, adjusting the System Prompt can significantly enhance our interactions with PC-AIs, making them more engaging and personalized. Next, we’ll explore more modifications to optimize your interactive experience.

# Modifying PC-AI System Parameters

Unlike ChatGPT or other Big Tech AIs, setting up a PC-AI for optimal performance involves modifying several settings. These adjustments, known as hyperparameters in AI terminology, are crucial for customizing your AI’s behavior to suit specific tasks. This section explains the main settings and their impact on AI performance.

Throughout, we assume you're using LM Studio as the chat client, where the settings are listed in the Settings panel on the far-right side of the user interface (refer to the right panel figure after scrolling below System Prompt).  However, most chat clients have similar settings that you can adjust.

![image](https://github.com/user-attachments/assets/b6deb78c-e0f1-41be-9738-da293cdc515e)

>**Aside: How AIs Generate Responses**

>Before we get into hyperparameters, it's helpful to understan how AI's generate their responses "behind the scenes".

>Now it may appear as if you're asking a question, and the AI is responding with complete sentences and paragraphs, it actually generates one word at a time until it reaches a stop word, also known as an end-of-sequence (EOS) token, which is inserted by developers during training. Once the AI generates this stop word, it pauses to allow you to ask another question.

>In short, an AI functions as a 'next word' generator. The key to controlling AI output lies in manipulating the next word probabilities.

>Everything you have typed, along with everything the AI has responded, is known as the context. Another important concept is the 'vocabulary', which is every word the AI knows.

>Every context influences the next word probabilities within the vocabulary.

>Example: If we give you the word ‘the’ and ask you what word comes to mind next, you might think for a while and give me a word, for instance, ‘man’. If we give you the phrase ‘the quick’, you might again think for a while then give a word, perhaps ‘rabbit’. However, if we give you the phrase ‘the quick brown fox’, you’ll immediately say ‘jumps’, because the context is sufficient to narrow down the possibilities to a specific word.

>Bringing this back to AIs generating words, if you simply type 'the', each word in the AI's vocabulary will have a low probability of being the next word. If you type 'the quick', then words associated with fast things like rabbits, cars, and runners will have higher probabilities than words associated with slow things like turtles, wheelchairs, and the elderly. Finally, if you type 'the quick brown fox', 'jumps' will have a high probability and all the other words a much lower probability. Here's an example of next-word probability distributions given the context "the quick brown fox":

>"jumps" — probability: 40% (.4)

>"runs" — probability: 25% (.25)

>"dashes" — probability: 15% (.15)

>"leaps" — probability: 10% (.10)

>"sprints" — probability: 10% (.10)

>Of course, in reality, an AI can have a vocabulary of 100,000+ words, and each word is assigned a probability.

>Now, often the most probable next word is not what you want, especially for creative tasks. Imagine using AI to help your write a song about the fleeting moments of youth that. If it includes the phrase 'the quick', you don't want it returning 'brown fox'!

>And this is where the chat hyperparameter settings come in. They can be adjusted to control the AI's response and make it more suitable for creative or technical tasks.

## Settings (aka Hyperparameters)

All hyperparameters are located in the right-most panel of LM Studio (see figure above; you may need to scroll down to view them). Adjusting these settings can significantly influence your AI's performance, allowing for tailored outputs based on your specific needs. Here are the main hyperparameters:

*Context-length (n\_ctx)*

In AI, the term 'context' refers to the information used by the model to generate its next word. This includes everything you’ve typed as well as the AI’s responses. Context is measured in 'tokens', which are roughly equivalent to words and punctuation marks. For instance, an AI model with a context length of 8192 tokens can consider over 8000 previous words, approximately the length of a 32-page essay, when determining the next word.

I recommend setting the context length to the maximum value supported by the AI model.

*Temperature (temp)*

The 'temperature' parameter in an AI controls the randomness of its responses, typically ranging from 0 to 1. A temperature setting of 0 will produce the same response every time. Any other setting will adjust the probabilities, making lower probability words more likely to be chosen by the AI (see example above, and imagine low probability words like "leaps" and "sprints" boosted from 10% to 25%). Big-Tech AI, like Microsoft's Copilot, often offer three temperature levels, labeled as 'More Creative' (likely set at 0.8), 'More Balanced' (around 0.5), and 'More Precise' (approximately 0.2).

The default setting for a PC-AI chat is usually 0.8, which is generally good for creative responses. However, it’s worth experimenting with different settings to find the one that best suits your needs.

*Top-K sampling (top\_k)*

AIs use the Top-K sampling procedure to determine how many words to consider for the next word. Remember, given a context, AIs have a huge vocabulary — often in the hundreds of thousands of words — from which to choose the next word. Each word has an associated probability (see example above). Generally, you don't want the AI to consider low probability words because it can lead to nonsense outputs.

The 'K' in Top-K sampling indicates the number of words from its vocabulary that the AI considers when determining the next word. The vocabulary words are first sorted from highest to lowest probability, and only the top K words are considered for selection. For instance, if you set K to 2 in our previous example, only ‘jumps’ and ‘runs’ would be considered for selection.

The default K in most PC-AIs is 40 words, which is generally a good starting point. But feel free to experiment with different values that work best for your needs.

*Min-P Sampling (min\_p)*

Similar to Top-K sampling, AIs use the 'Min-P sampling' procedure to determine how many words to consider for the next word. The 'P' refers to the minimum probability a word has to have for consideration (think of an employer specifying a minimum GPA for best consideration).

Given a context, the AI sorts all the potential next vocabulary words from highest to lowest probability, and only considers those words that a probability of P or higher. In our example, if P is set to 15%, the AI only considers "dashes" (15%) , "runs" (25%), and "jumps" (40%) for the next word.

The default in most PC-AIs is .05 (5%), which is good for creative output. As always experiment depending on your needs.

*Top P Sampling (top\_p)*

The final sampling procedure we cover is 'Top P sampling', which is also known as 'nucleus sampling'.  Like Top K and Min P sampling, AIs use this procedure to limit the number of words considered for the next word. Similar to Temperature and Min P sampling, given a context, Top P sampling sorts the next word probabilities from highest to lowest. However, instead of considering a fixed number of top words (Top K) or words with a minimum probability or higher (Min P), Top P considers a subset of words such whose sum of probabilities is at least P.

For example, if P is set to 65% then only "runs" (25%) and "jumps" (40%) are considered for the next word.

The default for Top P sampling is 95%, which again is useful for creative conversations and instructions, but that you should adjust depending on your use case.

*Tokens to generate (n\_predict)*

Given a context, this is how many next words to generate. The AI will try its best to stay close to this limit, but it is not guaranteed. Set to -1 to have your AI generate words until it hits a stop token.

The default is -1, which is usually what you want.

*Repeat Penalty (repeat\_penalty)*

The final parameter we consider is repeat penalty. Similar to Temperature, the repeat penalty modifies the probabilities of the next word but only if the word has already been used, i.e., already appears in the context or conversation.

Recall, given a context an AI generates next-word probabilities for each word in its vocabulary. The repeat penalty lowers the next word probabilities of those words that the AI has already used.

The default is 1.1, which is good for generic conversations. Increase for creative conversations.

*GPU Offload & GPU Layers (n_gpu_layers)*

If your computer has a graphics processing unit (GPU), you will want to load as much of the AI model into your GPU as possible. GPU memory is significantly faster than standard computer memory (RAM), and running the model on the GPU can make it 25 times faster or more compared to running solely on your computer's memory.

To enable GPU acceleration, check the _GPU Offload_ checkbox and click the _Max_ button. If done correctly, you will see the text box labeled _n_gpu_layers_ display "max" (refer to the image below).

If you do not have a GPU, uncheck the _GPU Offload_ checkbox. As long as you have enough RAM to hold the AI model, it will still run, though at a slower speed compared to using a GPU.

![image](https://github.com/user-attachments/assets/6e5ed172-74ab-4277-8c5f-0724c741f3df)

*Stop Strings*

A final important parameter to set is the _Stop Strings_. When engaged in an extended conversation with a PC-AI, it may start anticipating your next comment or question and simulate being you. To avoid this, preface your input with your name followed by a colon, e.g., `Nick:`, and then click the Add button (see image below).

If the PC-AI starts to simulate you, it will generate your name, notice that your name is part of the list of stop strings, and stop itself from simulating you. You can enter more than one stop string, which is useful if you're playing multiple roles in a group discussion simulation.

![image](https://github.com/user-attachments/assets/83c2d19b-a430-4156-9ca0-2a19f142d5b2)