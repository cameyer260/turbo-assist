# Turbo Assist

## Team Information

There were many interesting projects that could have been chosen to work on. The project that will be discussed and worked on in this document is Turbo Assist. For this project the group consists of Jacob Grandone, Elijah Garcia, Carley Emig, and Christopher Meyer. The primary contact will be for David Stahl.

## Project Overview

Turbo Assist, the project, is primarily intended to solve the issue of having to take time out of the day organizing thoughts about a wide variety of things in some form of notes app. These thoughts range from the important like, to-do lists, appointments, and work obligations, to the more mundane like restaurants that you want to try, calling a grandparent, or changing a lightbulb. The goal of Turbo Assist is to be able to quickly load a variety of media including video, audio, images, and text into the program and have an artificial intelligence (AI) assist in organizing the media into different categories and add metadata based on the content of the input. The sponsor for this project is David Stahl.

## Objectives and Success Criteria

## Stakeholders and Personas

The main stakeholder in this project is David Stahl. He is the sponsor and the only client, and he is also the person Turbo Assist is mainly being built for. He has stressed several times that he wants the project to be highly modular and customizable. It appears that he mostly wants a strong tool that he can use and upgrade himself, or with others, from there onward; i.e. he is not looking for a product to sell to people or list publicly. This would, however, make any future developers stakeholders as well, since the project needs to be easy for someone else to pick up and understand. The development team, Jacob Grandone, Elijah Garcia, Carley Emig, and Christopher Meyer, is responsible for planning, designing, and building the project. Beyond them, anyone who ends up using the app is a stakeholder too, whether that is David, a friend or family member he shares it with, or us.

Even though David is the main user, Turbo Assist could be useful to almost anyone who has a lot to remember. To keep that range in mind, we have outlined a few personas.

David wants to be able to pull out his phone, tap a widget, and say what is on his mind without opening an app or organizing anything. The example he gave was walking out of his house and noticing that the light bulb in his garage needs to be changed. He wants to say it out loud in a few seconds and trust that Turbo Assist will clean it up, organize it, and remind him later so it does not get forgotten. Privacy matters a lot to him, and he would prefer that his thoughts stay on his own device and are not sent anywhere else.

A few personas, for example, could be students as they have to remember staying on top of all their schoolwork as well as searching for work and internships outside of school and building up their resume and experience with relevant projects; working professionals as they could have to deal with meetings, deadlines, obligations, and personal errands; and families, as they could need to track appointments, trips, chores, and would likely value privacy as well.

## Preliminary Scope

The overall scope of this project is to create a mobile IOS app/dev build through TestFlight that supports quick additions of text, audio, image, or video input, which is then cleaned and managed by a backend AI model, which the user can then request back to review and reflect on. The LLM is expected to receive noisy data to then organize and structure with generated metadata and tags which can be edited manually by the user. 
We will also try to implement a widget system that allows the user to submit data from their home or lock screen if they wish, rather than having to open their phone and open the app to write down a quick thought.

## Requirements

## Assumptions and Constraints

There are a few assumptions that are involved in this project. The initial target for this system is the iOS mobile device. We will make the first prototype focus on Apple or Android devices. First, it does not have cross-device synchronization. The application only needs to function on the user’s phone. The processing will occur directly on the phone, and some may occur through the backend which is online. We are going to use LLMs for AI that can be capable of running on mobile devices. Some constraints might be that we might not be able to implement every feature that the client wants. With this in mind, the main functions will take priority over the features that are optional. Since we are running this system on the phone, the LLMs may only have available processing power, memory, battery consumption, and storage. How we have the data organized has not been fully discussed yet. We know that we will have the AI make titles, summaries, and tags, but have not figured out the organizational structure. We will figure out the structure more as the project develops.

## Risks and Issues

There are several risks that could affect Turbo Assist, and it is better to identify them now than to run into them during implementation.

The biggest risk is whether a language model can run well enough on a phone. David raised privacy as a major concern and would strongly prefer that everything run on the device, so we are leaning toward a local solution and away from a server. The limited processing power, memory, storage, and battery of a phone make this difficult. Fortunately, the job we are asking of the model is fairly light. It mostly needs to clean up a thought, such as fixing the grammar, making it shorter or more organized, and then give it a name and a tag, and most of the work will be done in regular code instead of by the AI. This means we do not need a highly intelligent model, and a small one may do the job. The uncertainty is whether a small enough language model exists that can run on a typical iPhone and still do this reliably. Voice transcription is a separate problem, but speech-to-text models already exist that can run on a device, so we plan to treat that as a separate piece from the language model. David also brought up the idea of building our own AI model. That is well outside the scope of this project, so we will use existing models and focus on finding the smallest one that gets the job done.

A related risk is that a fully local approach may not work as well as we hope. If a local model turns out to be too slow or too inaccurate, we may need a backend, such as a virtual private server, to handle some of the work. David has said a server is not off the table, and he mentioned he could help provide a server or a computer if we needed one, so we have a fallback. Our plan is to start locally and only move work to a server if we have to, and to be clear about exactly what data leaves the device if that happens.

Another risk is the accuracy of the AI. A small model is more likely to make mistakes, like giving an unhelpful title or the wrong tag, and a wrong tag could make something important easy to lose. Though, considering the complexity of the work, I don’t think this will be a huge risk. I think getting an LLM that can run on the phone in the first place will be the risk with the model. Also, even if there is a minor mistake made, the user will catch it during the daily or weekly rebriefs and can correct it there.

There is also the risk that we fail to make the repository easy for others to pick up and customize as well as use themself. Therefore, we must make sure to make it as modular as possible, follow best software engineering practices, write clean, readable code, and provide good documentation. We need to make sure we remain organized through the entire development lifecycle.

Finally, there are risks from the platform and from scope. The home and lock screen widgets may be limited by what iOS allows, and distributing through TestFlight means working within Apple's rules.
