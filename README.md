<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up Multiple Slots in a Lex Chatbot

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-ai-lex5)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

## Build a Chatbot with Multiple Slots

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-lex5_67890123)

---

## Introducing Today's Project!

### What is Amazon Lex?

Amazon Lex is a service for building conversational interfaces into any application using voice and text. It is useful

### How I used Amazon Lex in this project

In today's project, I used Amazon Lex to configure multiple slots with a shared slot type, implement a confirmation prompt, and utilize the conversation flow and visual builder to enhance my chatbot.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was encountering an error after deploying my bot with CloudFormation, specifically that the Lambda function permissions were incorrect and prevented values from passing back to the chatbot. I had to troubleshoot this by creating a new Resource-based policy statement to grant the chatbot aliases access to invoke the function.

### This project took me...

This project took me 2 hours.

---

## TransferFunds

An intent I created for my chatbot was TransferFunds, which allows users to transfer money between bank accounts. It uses two slots of the same type, sourceAccountType and targetAccountType, along with a transferAmount slot, and includes a confirmation prompt to verify the transaction details before proceeding.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-lex5_67890123)

---

## Using multiple slots

For the TransferFunds intent, you had to use the same slot type twice because it's common for multiple slots to share the same slot type when they represent similar but distinct pieces of information. In this case, both the source and target accounts are types of accounts, so they can both use the accountType slot type. Using clear slot names like sourceAccountType and targetAccountType helps to differentiate them and maintain clarity in your chatbot's conversation flow.

Confirmation prompts are a feature in Amazon Lex that typically repeat back information to the user for them to confirm. For example, the bot might ask, "Are you sure you want to do x?" If the user confirms the intent, the bot proceeds to fulfill it. If the user declines, the bot responds with a pre-configured decline message.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-lex5_97dc2351)

---

## Exploring Lex features

The conversation flow feature in Amazon Lex provides a visual representation of your intent, showing every step in a conversation in a logical, chronological order. It updates as you edit the intent and can even suggest additional responses you might want to add. You can click on chat bubbles within the flow to go directly to an edit screen.

A visual builder in Amazon Lex transforms the setup page into a flowchart, providing a visual representation of the intent you've built. It allows you to see the structure of your chatbot's conversation at a glance, and in the future, you could even use it to build your intent from scratch.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-lex5_12345678)

---

## AWS CloudFormation

AWS CloudFormation is a service that provides an easy way to create and set up AWS resources. It's an infrastructure as code service, meaning you use a file to describe all the resources you want to create and their dependencies as code. This template can then be used to create, update, and delete the entire stack of resources you described, rather than managing them individually.

I used CloudFormation to deploy BankerBot in seconds and resolve connection issues with the deployed bot, which automated the deployment process and ensured all resources were correctly configured and linked.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-lex5_c4fc89af)

---

## The final result!

Re-building my bot with CloudFormation took me seconds to deploy, and a few minutes to delete the stack.

There was an error after I deployed my bot! The error was that the Lambda function permissions were incorrect, preventing it from passing values back to the chatbot. I fixed this by creating a new Resource-based policy statement in the Lambda function's permissions to grant the chatbot aliases access to invoke the function.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-ai-lex5_505be5b8)

---

## Using the visual builder

---

---
