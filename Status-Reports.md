## Week of 2/21/22

This week was spent cleaning up older work that I was working on with Submitty. Since the issue I will be working on overlaps with the previous work I did with Late Days, I spent some time wrapping up older PRs and bug checking.

## Week of 2/28/22

Started working on [Issue#7194](https://github.com/Submitty/Submitty/issues/7194). This deals with a mistake in the TA Grading page that has instructions on late submissions and how to roll them back. There was incorrect instructions on submissions and unexpected behaviors for Team assignments. 

I worked on the issue and discussed some hiccups I encountered during stand-up. After clearing up the confusion, I created the Draft PR [#7703](https://github.com/Submitty/Submitty/pull/7703). Another semi-related PR was created that will make the TA grading page more readable for team assignments ([#7702](https://github.com/Submitty/Submitty/pull/7702))

## Week of 3/7/22

Spring Break :)

## Week of 3/14/22

This week I have been working on the issue I discovered while working on other late day issues. This came up while discussing some ideas with Professor Cutler and the rest of the Submitty team. Issue [#7733](https://github.com/Submitty/Submitty/issues/7733). There have been a few hiccups while trying to work on this. The error checking has been a bit slow because of the way the gradeable submission code works.

## Week of 3/21/22

I finally finished working on the Issue [#7733](https://github.com/Submitty/Submitty/issues/7733). After some testing and chatting with the team I made some changes that I am happy with. I created the PR [#7771](https://github.com/Submitty/Submitty/pull/7771). It is currently a draft PR as it relies on another PR that is waiting to be merged.

## Week of 3/28/22

Did not get much done.

## Week of 4/4/22

Entire week filled with trying to fix my local Submitty. My vagrant is not working, so I am trying to debug.

## Week of 4/11/22

Found out the issue that caused my Submitty to break. The changes I made to my computer with WSL2 caused my VirtualBox to have trouble connecting to my local server through SSH. There was also an issue with the Windows Hypervisor Platform.

I spent some time rebuilding my test course and example gradeables for some test cases I created for my PRs.

Also had covid :')

## Week of 4/18/22

Worked on reviewing my older PRs. I found some issues with my [late day triggers PR](https://github.com/Submitty/Submitty/pull/7338). The syntax for the SQL I write was no longer working. I had to change my triggers to use the keyword `PROCEDURE` instead of `FUNCTION`. I also had to correct my trigger functions to have conditional cases for any updates, inserts, and deletes. The NEW and OLD records were no longer guaranteed to exist.

I also ended up revisiting [triggers test PR](https://github.com/Submitty/Submitty/pull/7671). I wanted to make sure my triggers worked against my new changes and that I was able to capture some recordings and screenshots of the testcases running. 