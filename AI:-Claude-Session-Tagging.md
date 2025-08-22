I use Claude in ways where I often want to find old chat sessions. Projects can be used as an organizational tool, but have drawbacks, and anthropic doesn't have a full-text search. I present a tagging system that is reasonably low friction. It lets you assign tags to sessions, and leverages Claude's intelligence to make the system easier to use. NOTE: this system is optimized for laptop use, not phone.

## Sample

Once the system is [set up](#the-system-initial-setup), it's easy to use. For example, let's say Claude and I just had a long discussion about exercise, personal trainers (and their costs) and how Claude might help me plan my workouts.
```
me: Please suggest tags.

claude: @health @money @claude
```
Note that Claude is suggesting tags according to a list that I pre-defined elsewhere, it's not making them up. I decide that the money and Claude aspects of the conversation weren't interesting enough to merit tagging, but @health is where I keep sessions about exercise. So I copy the "@health" tag, pull down the chat title rename control, change the title a bit to better reflect the info, and paste in "@health".
```
Rename Chat: Exercise Q&A @health
```
I didn't have to remember which tags I have defined - Claude narrowed it down intelligently - and I didn't have to worry about mistyping the name. I've used tagging systems in the past where you end up with tags "humor", "funny", "LOL", "hummor", etc. Claude helps prevent tag pollution.

But maybe the "@health" tag is getting too crowded because the topic is too wide. So I want to create a separate "@exercise" tag. No problem - add it into the renamed chat title. But you're not done yet. Now you have to add it to your user preferences, which is just a couple of clicks away. See below for details about that. Adding a new tag is a bit more work, but using existing tags is easy. You can even move sessions out of "@medical" and into "@exercise" by renaming them, or you can have a session in both - a session that talks about the health benefits of cardio vs. strength exercising belongs in both "@health" and "@exercise".

**But what do you do with tags? How do you use them to find an old chat?**

Go to a special page (described below) that lists all your tags. Each tag is a clickable link. When you click it, it shows you a list of the chat sessions that have that tag (including the full chat title). Now you have a small list of relevant sessions to choose from.

## The System, Initial Setup

1. Define your tags in your user preferences as follows:
   ```
   I have a tagging system. My current list of tags are below, along with
   parenthetical clarification and URLs. When I ask you to suggest tags for
   a chat session, use your understanding of the session so far to sort and display
   the sorted list on a single line, with the most applicable tags
   first. With this list, do not include any explanation or clickable links,
   just the sorted list of tags.
   Here is a list of tags I can apply to sessions:
   @bash (Linux shell)
   @claude (operational and usage info, not AI discussion)
   @history
   @kid (mostly topics related to my grandson)
   @literature
   @movie
   ...
   ```
   Keep them in alphabetical order.

   Maintaining tags in the future is easy - just go into your settings and modify the list.

2. To browse your tagged chats, create a chat session with the following prompt:
   ```
   Claude, please show me my current tag list in a table consisting of two
   balanced columns. Embed it in your response, don't make an artifact for
   it. Make each tag a clickable link directed to the URL:
   "https://claude.ai/recents?search=%40<tagname>". For example,for the tag
   "@bash" make the link "https://claude.ai/recents?search=%40bash". Do not
   include the parenthetical explanation.

   Note to self: middle-click the link to avoid the web interface pop-up.
   ```
   This displays your current tags for browsing purposes. The alphabetical order helps make the tags easy to find. If you want to see the list of sessions with the "@bash" tag, just middle-click on that link to open a new browser window with the search results.

   "Star" this chat session for easy access.

   As you add new tags to your user preferences, you'll want to go back to this session and "edit" the prompt and resubmit (without change) to get the latest list. Or just do that any time you want to look at the list to make sure the table is current.

   If you have too many tags to browse and you don't feel like hunting for the right one, just ask Claude. "Please suggest session tags as clickable links to find movie recommendations."

Your system is now set up. See the [Sample](#sample) session above for how to use it.

## Why Not Projects?

Projects are great! I use them all the time for subject-specific context and instructions. But they aren't well-suited to organizing chat sessions for two reasons:

1. Once a session is started, you can't change its project ownership. For example, I might ask a quick question about a movie without a project, and it ends up containing recommendations for other movies I want to see. I can't add it to the "movies" project.

2. Conversation drift can make a session suitable for multiple subjects, but a session can only be in one project.

## Full Text Search?

ChatGPT has a full text search feature. If you want to find an old chat session, just enter a search term and it will show the hits.

If Claude that, I would use it. But I would still want a tagging system. If I want to find an interesting session where Claude and I talked about God, I could search for "God". It would find every instance of "God only knows", "God willing", etc. Remember the bad old days of search engines that couldn't do a decent job of ranking so you ended up with too many irrelevant hits? Simple full-text search is that.

## What's Missing?

The whole session rename thing has some friction. Ideally Claude would maintain a list of suggested tags along the side of the chat window, in relevant order, with the currently-selected tag(s) highlighted.

Thinking bigger, it would be nice if I could simply tell Claude in natural language what I'm looking for ("I think it was last week that you told me what squats are for") and Claude would search all my sessions. No tags necessary since Claude will scan everything and find it by *meaning*, not keyword. But for users with hundreds of chat sessions, this would be a huge load on Claude, so I guess I understand why they aren't doing it.

## ChatGPT?

I've only played a bit with tagging on ChatGPT (I mostly use Claude). ChatGPT does support renaming session titles and it has user instructions. But to my knowledge it doesn't have a search URL that will operate on chat titles. This means you can't have a page with clickable links for each tag that shows you the matching sessions.

More importantly, I couldn't find a way to search chat titles. So adding tags to titles isn't very useful. ChatGPT does have full text search across your chat sessions, but full text search is often not as useful as tagging. I searched for "math" and found lots of sessions that included the word, but few of those sessions were actually *about* a math-aligned subject. So you would have to put something like "tag_math" into the chat session itself, which has its own drawbacks. E.g. you can't remove or rename a tag that you've added to the session.

Maybe somebody with more experience with ChatGPT can refine my system to be better aligned with its web interface.
