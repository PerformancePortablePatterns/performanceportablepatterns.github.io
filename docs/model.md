---
icon: lucide/brain-circuit
---
# Think portable - A (limited) mental model
Multiple models and ways to think about heterogeneous and parallel programming already exist in the literature.
Nevertheless this website introduces yet another one - why?

Heterogeneous parallel programming has many restrictions, and programming in a portable way even more.
While writing about the [Restrictions](restrictions.md#), I noticed that it helps me to think about portability via a simple model that is correct most times and look at specific restrictions when I encounter something that is outside of what the simple model captures.

This prompted me to write down a relatable model that is easy to remember and that avoids (almost) all of the pitfalls and restrictions of porable programming.
It is not a model in a scientific sense but a way of thinking about the code you write that will help avoid errors and write portable code.

## Your job title is "Main Thread"

When you launch a program on a computer, it will start with a thread at the start point of your program. In many languages this start point is called the `main` function and consequently the thread that is created to run your program starting at the main function is called "Main Thread".

**Think of yourself as the "Main Thread"**.

You are the one executing the next instructions, you decide based on values or inputs, you ask for resources, and you need to keep track of when to give them back.
"But I am the programmer not the program" you might say.
But if you see yourself as the Main Thread the source code transforms into a tangible story of your workday.
The code you write is just you writing down what you will do as Main Thread on your next workday.
That makes it relatable and thus easy to remember, while also shifting the focus on your role as the coordinator of your program.

If you don't want to read the rest of this page here is the **TL:DR**

**Correct portable programming is if you as "Main Thread" can work with all kinds of asynchronous accelerators, because you do not rely on specifics of how the accelerators perform the work. Performance can require additional tuning of individual workitems for specific accelerators**

### Your workplace

You sit at your desk and look at what supplies you have for performning your task:

 - You have a **pneumatic post system** behind you that can store and retrieve information to and from some sort of storage. But you have no idea how it does that internally and you have to request the storage before you can use it from the secretary. (Corresponds to potentially multiple memories with different characteristics)
 - You have your desk and paper, a pen, and a document shredder. So you can note down things, copy information, and also destroy it. (Corresponds to Main Thread executing instructions using its stack memory)
 - You have potentially multiple document organizers that work like a **first-in first-out queue for various contractors** that you can use to delegate tasks. They work independently from you by sneaking into your office without knocking and taking whatever is next in the queue. If you want to know that they are finished with a task, you will have to observe and wait for them to came back. But more on that later. (Corresponds to potential parallel queues on accelerators that you can send work to)
 - You can contact the **secretary** (shared with your whole department), but she can only do certain tasks that are centered around organizational needs. She can try to reserve storage for you but you have to promise to return it or she will be mad. She also can tell you which of the queues you have on your desk are staffed with a contractor and send them into your office. (Corresponds to the runtime/driver/OS services)

But let's dive right into your workday and see how it goes.

### Don't do everything yourself, compartementalize, delegate, and orchestrate

Ok, so your workday started and (of course) there is stuff to do. Of course it is important, needs to be correct, and should happen fast.
You look at your tasks and the amount of work is unfathomably large. It would just take you millions of years to do all of these calculations yourself.
So you decide to use your computation only where you need to and outsource wherever it makes sense.

Therefore, your goal becomes to compartementalize the work into tasks that you can delegate to the contractors so you can focus on orchestrating them.
So you ask the secretary what contractors you can outsource to and she sends some guys into your office. They just wait behind their respective queues on your desk and stare at you.

You know from your training, that you can give them some sheets of paper from your desk and they will walk off with them and perform the task you wrote down for them.
You don't know how they are doing the task, but they might have a whole team of workers that they instruct.
To make matters worse, when they are finished and come back to your office they probably do not bring back anything. Turns out most just take the information you put into the queue for them and shred it and all results you did not instruct them to put into the storage system, as soon as they finished the task.

You could of course only delegate to a contractor that you have interned with in the past and thus know their internal working process.
But these processes might have changed. So you should strive to organizing yourself to work with any existing (or future) contractor.
So if you organize yourself around the asynchronous queue system without relying on behavior specific to any contractor you can work with any contractor that can work with this queue system.

Ok, back to delegating. Directly handing information to a contractor and expecting them to report some values back does not work.
But you have this sophisticated pneumatic post system that you can use and you know that you can ask the secretary for storage a particular contractor can access.
Great, so as long as you tell the contractors to deposit a particular result in a particular storage address you can instruct them to save values they compute.
But you have to keep track of which storage address is used by whom.
Not ideal, but something you can work with.

But how do you get the result? Lets presume you look up and the contractor is back in your office. So they finished your task.
Ok, you want to retrieve the storage at the special address that your secretary gave you and that this contractor also had access to.
But as the pneumatic post system uses different pipes you can not rely on being able to directly request this address to be delivered directly to your office.
If they are not compatible you have to ask the secretary to request the storage to be copied into the pipe system of your company.
For that you have to know the address of where the information you want to have copied is stored, how long the information is, and where in your company's system you want it to be copied to.
More coordination work for you, but manageable.

### Plan for herding contractors that don't report

Ok, so the essence of your plan to get effective use out of the contractors is to ask the secretary for storage that a particular contractor that you want to delegate work to can access.
You will ask for as much storage as you know the calculation will need and you will keep track of it yourself. After all you need to remember when to give back the storage to the secretary.
But you have never seen this storage so you can not rely on some specific values being stored there.
You could ask the secretary to have it overwritten with a specific value, or you let the contractor you selected write something to the address. But you should make sure to not tell the contractor to read from this memory while it is still in this unknown state.

So you write down the the instructions, plus the storage address, and potentially some values from your previous computations and put it in the respective queue for the contractor.
Lets call this submitted work and corresponding arguments a "workitem".
By giving some instructions and a storage address that you know they can access, you effectively worked around their attitude of just shreding your workitem and any values they compute along the way after they are finished with the task.
So lets see it in action.

Once the contractor grabs the workitem from your queue they head out of your office. Therefore, you have no idea what or how they are doing things or what state the work is currently in.
The only thing you can rely on is them returning to your office once they finished all their tasks. But if you are busy in your own work you will not notice they snuck into your office.
Therefore, you deliberately have to look if they returned to your office.
Of course you can just play it safe and just sit there and wait for them to return doing nothing but looking for them. But this way you will spend a lot of time waiting for a single contractor while you could be enqueuing other work to other contractors (or the same one in fact).

Alright, so you go and carefully think about how to break your task into subtasks, how they depend on other tasks being finished and which memory address in use by which task.
It would be bad if you compute things in the wrong order or if you hand a storage location to one contractor while another one is using the same storage.
And as you can not see the status of the work the contractors are performing you have to carefully think about when do you have to wait for a particular contractor to return so you know that they finished their previous tasks.

The contractors and their workers excel at following instructions as fast as they can. This might sound good, but also adds more coordination for you to write into the instructions.
For example you need to tell the contractors when they have to coordinate or synchronize their workers or have them form a line to update a storage address that multiple workers would modify at the same time otherwise. Left to themselves, they are happy to all overwrite each other.

Naturally, it would not be a good idea to give two contractors the same storage to write to (remember, once they are outside of your office you have no idea what they are doing).
Even giving an address to read to one contractor while another contractor might still write to it is asking for trouble.
Likewise, it does not make sense to hand them something delecate that needs special care at disposal. You don't know if they follow instructions to properly destroy it or just dump it in the shredder and leave.

So you have to plan workitems, storage addresses, think about when workers need to synchornize and proper destruction of delecat things. Additionally, you need to plan when you look and wait for a contractor to finish the work you put in their queue.
This is your life now.

### What about library functions?

But what happens if you don't coordinate things yourself but simply use a library function?
Think of it as creating a more elaborate subcontract with someone that is like you.
You ask them to orchestrate something for you and they will give you some guarantees of what they will do for you.
Some ask you to manage storage and hand it to them, others manage storage for you.
But all of these contracts differ so you will have to look up what a library guarantees you before relying on it.
Nevertheless, libraries are very effective tools to help you do your job and focus on what you actually want to spend your time on.

### You might not be alone

All of this is a lot and your job has changed from calculating things yourself to managing, organizing, delegating, and orchestrating others.
But if you do your job right, you can tackle things this way that you could never do alone.

Sometimes you wonder if there is others like you.
And to no surprise - there are many.
Some work in the same company, in similar jobs as you and you all work together on a very large computation.
You all have the same secretary and sometimes you send messages to the others to coordinate.

But there are also others that are outside of your company and complete strangers to you.
You don't know what they do, but you notice that sometimes your contractors take longer for workitems or are not available at all.
This slows you down, but if you did your job correctly when you can still trust your results even if some contractor in your elaborate scheme take longer to finish a workitem.
And since your result being wrong means you have to start all over again, better check if a contractor is back where you need to than simply hoping for them to be fast enough.

### A note on out of order queues, task graphs and events

There are other ways of managing contractors that allow automatic overlap of work even within a single queue.
Nevertheless, they are deliberately kept outside of the scope of this (simple) model.
They often work via events or other tokens that can be used by the "Main Thread" to check if a particular workitem is finished. The analogy in this model would be a contractor that hands you back a token with a phone number that you can call in order to check if a particular workitem you put in the queue is finished.
Task graphs allow to explicitly express the dependencies of different workitems. In the current model giving a graph to a contractor allows is like giving them instructions, arguments, and dependencies between subtasks and letting them decide when to do which subtask.
