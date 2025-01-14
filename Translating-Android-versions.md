# How to translate the Android version of Succubus Duel
Because android normally limits you from accessing the scoped storage of apps (which is where the CSV folder is located), translating the mobile version of the app can be a little tricky, and to be honest, took me a good while to work things out too.

In this section, I'll do my best teach you how to easily patch the android version of Succubus Duel ^^

There are two ways: 
- [The Easy Way](#The-Easy-Way)
- [The Hard Way](#The-Hard-Way)

# The Easy Way
**Pros:**  
- Requires no technical knowlege and is pretty basic to perform  

**Cons:**  
- The process can be quite tedious to repeat and may also take a while  
- Requires you connect your phone to a computer

Prerequisites:
- A PC
- A USB Drive

This way is the most straight forward way. Though copying the files in this way can take some time. Because Android normally limits accessing the android/data folder, you'll need to plug your phone into your computer to do this step.

1. Download the translation patch [here](https://github.com/Giratena/Succubus-Duel-English-Translation/releases)
2. Plug your phone into your computer (choosing to browse files in explorer when prompted)
3. Copy and paste the translation patch files into the English folder of the app. This folder will usually be something like: 
 `Android/data/com.IrojikakeMatomeBlog.SuccubusDuel/Files/CSV/Language/English`
4. Open the app, and you should see the translation in the game!

# The Hard Way
Pros:
- No Computer Required
- Quick and repeatable once set up
- Always have the latest translation without needing
 
Cons:
- A little tricky 

Prerequisites:
- [Termux](https://play.google.com/store/apps/details?id=com.termux)
- [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)
- A Github account

This way is basically setting up a way to automate patching the game without the need of a computer. It's also repeatable, and easy to quickly patch the game with the latest version of the translation at any point. This is the method I have set up so I can quickly translate things in the game and then test it on mobile ^^

It is however a little tricky and will require some technical steps that I expect many may be unfamiliar with. Still, I'll do my very best to explain how to do it!
