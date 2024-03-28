## Overall Design 
Notes:
- The redesigned site is more spacious with more breathing room to allow easier digestion of information. 
- The types of information are given more distinction for faster recognition. 
- And a new emphasis on information hierarchy increases the scanability to make it much more engaging. 
- The typeface transition from Verdana to Avenir gives the site a fresh and modern feel while offering a very pleasant reading experience. 

### Homepage
Before:  
<img width="896" alt="Hacker News Homepage with listings of submissions" src="https://github.com/markbranly/hacker-news-modern-ui/assets/78463/3da950bc-adb0-4580-8aa6-a9df49949c02">

After:  
<img width="896" alt="Redesigned Hacker News Homepage with listings of submissions" src="https://github.com/markbranly/hacker-news-modern-ui/assets/78463/609213f5-b2f6-47fa-8225-de269f0c3d91">

### Submission 
Before:  
<img width="896" alt="Redesigned Submission page with actions, comment form, and first comment" src="https://github.com/markbranly/hacker-news-modern-ui/assets/78463/fbe0b4d2-15fd-4d1d-9880-a342adb69c90">


After:  
<img width="896" alt="Redesigned Submission page with actions, comment form, and first comment" src="https://github.com/markbranly/hacker-news-modern-ui/assets/78463/6403fb9b-93fb-40f0-9202-3083adbb2422">


## Features

### Submit Button
Perhaps, the single most important feature of a link sharing site is the submit button. Yet, at Hacker News, it blends into the header with everything else, belying its importance. Here it has been given an icon button treatment, elevating it to a call to action. 

### Upvote Arrows
This tiny feature is at the heart of Hacker News. Without upvotes, the site is just a chronological list of submitted links and comments. Upvotes drive how we engage with the site and what makes it great. Yet, they are minuscule and feel wildly under valued. 

In this redesign, we’ve made them feel more branded, more engaging, and more attention grabbing by turning them into little buttons. 

### Missing Upvote Arrows
There are three situations where the upvote arrow completely disappears, leaving a hole that tells you nothing about why the arrow is missing. This empty space is exacerbated by our improved emphasis on the upvote. 

1. Upvoted! The most egregious of the missing upvote arrow cases is when the user chooses to upvote a submission or a comment. This should be celebrated! Yet, the only indication that you’ve upvoted something is that a new “unvote” link appears in the actions of the item—and those expire, leaving absolutely no indication! In this redesign, upvoted items are turned to gold to reflect the praise the user has shown them. 
2. Flagged, Dead, or Deleted comments. In all of these cases, which you can read about in the Hacker News FAQ, the upvote arrow is removed as you can no longer interact with the comment. This is the most understandable of the missing upvote cases but it still misses the mark. Because, in all of these cases, the thread is collapsed by default.  While we can’t distinguish between these cases using the markup alone, we can indicate that is one of them by “throwing a flag on the play” so to speak, filling the empty upvote hole with a strong indication. 
3. Collapsed comments. The thinking, of course, is that it’s collapsed, you shouldn’t be able to upvote it. This is true but the issue is that there is no indication of why it is collapsed. And that offers value to the user.  Did I collapse it because I read that thread already? Did I upvote it or can I still? Or was it collapsed when I happened upon it the first time? In this redesign, each case is apparent when collapsed. Upvoted comments remain gold. “Removed” comments have their flag. And comments that you can still upvote are desaturated and disabled, indicating the opportunity to upvote still exists.


### Downvoted Comments
In Hacker News, downvoted comments are progressively faded until they are barely visible. Aside from being a weak signal that leaves the user guessing how severe the amount of downvotes is, it is an accessibility issue that forces the user to a new page to get to a readable contrast. In this redesign, downvotes have been clearly identified with a border and label that provides a “level” indication of the severity. The scheme is brown, which in context, makes them unattractive. They are slightly faded (still within acceptable contrast ratios) but are returned to full contrast on hover. 

### Collapsed Comments
Apart from the improvements already mentioned in the Missing Upvote Arrows discussion, collapsed comments have received a couple of other usability improvements:
1. The collapsed toggle has been given extra weight and extra contrast, elevating its importance as the main way you interact with collapsed comments. 
2. A slight transition animation has been added to minimize the shock of the abrupt change in layout and provide a stronger indication of what just changed. 

### New Users
New users to Hacker News (or “noobs” as they are still referred to in some contexts of the site) are indicated in green. Of course, this color-only indication is an accessibility issue as it is totally lost on our colorblind users. The sparkle indication from New item on the main nav has been added to give a fun and engaging, secondary indication.

### Page Titles
Hackers News has absolutely no “You are here” signposts, including the page title. Strangely, these are available on every page, hidden in the markup in precisely the right spot. They have been exposed to the user to reinforce the sense of place. 

### Submission Lists
Viewing a list of submissions is the core experience of Hacker News. One thing the existing design does successfully is emphasize the titles of Submissions over all else, making it very easy to scan the list and spot interesting topics. Unfortunately, it achieves that goal at the expense of everything else. Contrast ratios are far too low. Everything is tiny and crammed together. 

In this redesign, Submission titles have increased in size and weight to emphasize them.  And everything has been given just enough breathing room to allow the user to digest the information without decreasing the density so much as force excessive scrolling. All Submission actions have been given an icon for instant recognition, rather than relying solely on their position.

### Submission Actions
There are two types of links available on Submissions (other than Jobs):
1. Info links, or view actions. These are the user, the age, and the number of comments. These links do double-duty—they provide meta information about the Submission, and they link to the relevant item. 
2. Standard actions. These are: Favorite/un-favorite, hide/un-hide, un-vote, search past submissions, edit, and delete (the latter two only available to the owner of a Submission, of course). 

The current design chooses to separate these two types of links, leaving the number of comments alone at the end of the list. This redesign groups them together and creates a more logical order. However, using CSS alone to achieve this goal creates an accessibility issue for keyboard-only users, as the tab order will not reflect the visual order on screen.	So, this decision should only be activated by a user decision. 

### Icons
The content policy enforced by the server restricts image assets to only those available on news.ycombinator.com. Not even data-uri formatted images can be deployed here. So, in order to:

1. Create a sense of unity among the library, and
2. Avoid using Emoji (which can be divisively playful or "young" in a UI), 

All that’s left is the rest of Unicode symbols, which are very inconsistent in terms of style and line weight across the huge library of glyphs. So, we’ve had to be a little creative at times. 

Some examples:

- Unicode has a smiling face, but its thin weight and dated appearance make it unsuitable for our redesign. Instead, a face-like character with no mouth (⚇ 0x2687) was chosen. 
- The Unicode clock character is far too intricate and detailed to be legible at small sizes. Instead, the white circle with upper right quadrant (◷ 0x25f7) was chosen for its resemblance to a clock. In the context, it suitably conveys its meaning. 
- The greatest struggle, and farthest reach our design makes in terms of iconography, was the comment/discussion icon. All available options for the standard dialog bubble metaphor simply wouldn’t work. Instead, we’ve chosen subset with a dot (⪽ 0x2abd). The metaphor here is an open mouth with a word coming out. Obviously, no one will instantly recognize this meaning, but as long as there is no previous strong association with this symbol, users will quickly learn its purpose. 

### Info Pages
There a few pages (FAQ, Guidelines, Security) that employ an entirely different layout from the rest of the site. While CSS alone can’t do anything about some usability issues like the lack of navigation on these pages, or accessibility issues like the choice not to use proper heading tags, it can make the reading experience better. In this redesign, 
- The reading size has been increased, 
- Headings have been given visual treatment to convey their place in the information hierarchy, and
- Links have been designed to be much more scannable and accessible. 

### Search
There are several issues with the search form: 
1. The input has no proper label. 
2. The input box is unnecessarily small given the available real estate, 
3. It is the absolute last element on the page. 

While it cannot alleviate them, this redesign pushes CSS to make to mitigate these issues.

1. Adding a proper form `label` is impossible with CSS, but by positioning the `input` over the word search and padding it (using the recently added `ch` unit), we can make it so that when the user attempts to click on the word Search, the intended result of activating the input is achieved. The familiar search icon is prepended to the word search as well for better recognition and aesthetic consistency. 
2. The input now runs full width. 
3. While moving the feature to the more conventional header location is not possible, promoting it to the first element in the footer is. Since this creates an accessibility issue for keyboard-only users, it needs to be activated only by a user decision. The font size has also increased to visually convey the importance. 

In addition, the styling has been updated to give the form a more modern and friendly appearance.