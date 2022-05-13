## 👋 Introduction
Now that I've learnt more about Eric, who he is, what he's comfortable with using and all the things he can do, this week it's time to write some code(with a lot of help from tutorials)!

This week I've been working on select/copy/paste by using voice.

## Interests
This week I've been working on the app. I found some tutorials online to help me out building this app for Eric.  The most interesting thing about working on this assignment is creating something exclusively for one person. Usually we design something for a larger audience so creating something for one specific person was new to me. 

Once I got the basics working it was time to start thinking ahead to the next testing day with Eric. Because of my interest there were some things I wanted to know so I could specifically design something for Eric.

List of things I wanted to know/test:
- If he would like to see the transcript of what he's saying on screen
- How Eric navigates with his mouse(maybe he can demonstrate?)
- How does Eric navigate on a page


Testing the app out myself it was a little buggy. Whenever I would use the command to select text, the text itself would disappear but the selected part would still be selected. 

<img src="https://github.com/AllyssaA/human-centered-design-2122/blob/main/src/assets/prototype1_rmarticle_bug.png" alt="Prototype bug, articles disappear" style="height: 100px; width:100px;"/> 


## 🧪  Test 2
Together with other students we all got our turn to test our prototype with Eric. We didn't really have a structure of who was going first or in what order, we naturally each took a turn to test our prototype.

### Quick recap 
- Eric uses his mouse with the side of his index finger, this way he's able to click the left and right mouse button. He uses right click to select/copy/paste. He has some difficulties moving his mouse around because of the muscles in his hand.
- Eric demonstrated through an Excel sheet how he navigates, the way he does this is with his mouse, to select he clicks a cell, right click to get all the options and clicks copy
- Prefers to use the scroll on his mouse as a button but has difficulties using the scroll as it is intended for
- Eric finds the search placement at the top far for him, he would have to move his mouse up and when he clicks the search bar he would like to start using his voice to search
- Eric would like feedback as to when the microphone is on or off
- He would like to be able to use his voice to make a selection of text eg, `select` this text `until` this text
- Visual feedback of the selected text

### 📎 My test
So how did my test go? Eric was able to test my prototype on his own laptop. I gave him the link for my prototype and I asked him to test my prototype. I did not want to give it all away. I wanted to find out how he would use my prototype and how I could improve the way he uses the prototype. First time loading my prototype the browser froze for a few seconds. That was not something that happened before when I tested the prototype Edge on my own laptop. I had written a section of instructions on the page and I found out Eric didn't read it but went straight for the microphone. He used the prototype in a way where he would try to copy a piece of text and in his mind using the copy command would automatically select the text, which didn't happen. After a couple of times trying to copy Eric finally read the instructions and found out he had to use the select command first before trying to copy. He was able to successfully select a part of a text, once he did that he noticed that the articles disappeared after he successfully selected a piece of text but did get the alert notifying that he had selected text. Once selected, without seeing the article, he was able to copy and paste the selected text. 

Eric gave me some tips on how to improve my prototype, the first thing was to keep the articles on the page, this was not my intention to remove the articles once the text was selected but Eric understood that it was work in progress and he was confident I would be able to fix this bug the next time we would meet. Eric liked that he was able to use one button to turn the microphone on and off because he wouldn't need to move his mouse around so much. He would like to get feedback from the text he had selected, maybe by highlighting the selected text and he would also like to get feedback from what he's saying into the microphone.

<img src="https://github.com/AllyssaA/human-centered-design-2122/blob/main/src/assets/prototype1.png" alt="First working prototype" style="height: 100px; width:100px;"/> 

## 🔏 Conclusion
Overall I think this was a successful test. I got answers to my questions. Now I know how Eric works with my prototype and where I can improve. Once Eric figured out to read the instructions first, he was able to work with my prototype. He liked that he could use the command select from and until to select text so he wouldn't have to speak out the whole section he would like to select.

## What's next
First thing on my list is to fix the bug where the articles disappear. Next I would like to add transcript to the prototype so Eric can see what the microphone picks up. Once I got that going I would like to add a highlight to the selected text.


## 📚 Sources
[Voice search react](https://www.sitepoint.com/voice-search-react/)

[Using the react speech recognition hook for voice assistance](https://blog.logrocket.com/using-the-react-speech-recognition-hook-for-voice-assistance/)

[Redux selectors](https://futurice.com/blog/answering-your-react-apps-questions-with-redux-selectors)

[Build voice navigation with react and speech recognition](https://aleksandarpopovic.com/Build-Voice-Navigation-with-React-and-Speech-Recognition/)
