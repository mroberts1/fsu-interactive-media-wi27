---
title: History of interactive media & games
instructor: Martin Roberts
institution: Fitchburg State University
term: Winter 2027
socialDescription: "Course syllabus. Martin Roberts, Fitchburg State University, Winter 2027."
---
<style>
.lain-ascii { container-type: inline-size; background: #000; line-height: 0; aspect-ratio: 630 / 389; overflow: hidden; display: flex; align-items: center; justify-content: flex-start; }
.lain-ascii img { width: 100%; height: auto; }
.lain-ascii pre span { display: inline-block; width: 1ch; }
.lain-ascii pre { flex: none; margin: 0 0 0 -14ch; padding: 0; background: none; border: 0; font-family: "IBM Plex Mono", ui-monospace, monospace; font-size: calc(100cqw / 72 * 1.15); line-height: 1.2; }
</style>
<div id="lain-ascii" class="lain-ascii"><img src="img/serial-experiments-lain-terminal.png" alt="Serial Experiments Lain"></div>
<script type="module">
const COLS = 120, ROWS = 34;
// Same styles as chafa-demo.sh. colors: 0 truecolor, 1 256, 3 16, 6 8, 4 black and white, 5 none.
// dither: 1 ordered, 2 diffusion, 3 noise. colorSpace: 1 din99d.
const STYLES = [
  ["block+border+space", { symbols: "block+border+space" }],
  ["ascii", { symbols: "ascii" }],
  ["ascii, no color", { symbols: "ascii", colors: 5 }],
  ["braille", { symbols: "braille" }],
  ["braille, no color", { symbols: "braille", colors: 5 }],
  ["sextant", { symbols: "sextant" }],
  ["half", { symbols: "half" }],
  ["solid", { symbols: "solid" }],
  ["stipple", { symbols: "stipple" }],
  ["hhalf+vhalf", { symbols: "hhalf+vhalf" }],
  ["2 colors", { colors: 4 }],
  ["8 colors", { colors: 6 }],
  ["16 colors", { colors: 3 }],
  ["256 colors", { colors: 1 }],
  ["full color", { colors: 0 }],
  ["block, 16 colors, ordered dither", { symbols: "block", colors: 3, dither: 1 }],
  ["block, 16 colors, diffusion dither", { symbols: "block", colors: 3, dither: 2 }],
  ["block, 16 colors, noise dither", { symbols: "block", colors: 3, dither: 3 }],
  ["ascii, no color, ordered dither", { symbols: "ascii", colors: 5, dither: 1 }],
  ["fg-only ascii", { symbols: "ascii", fgOnly: true }],
  ["din99d color space", { colorSpace: 1 }],
  ["preprocess off", { preprocess: false }],
];
const render = async () => {
  const el = document.getElementById("lain-ascii");
  const img = el && el.querySelector("img");
  if (!img || el.dataset.ascii) return;
  el.dataset.ascii = "pending";
  try {
    const { default: Chafa } = await import(new URL("lib/chafa-wasm/chafa.js", document.baseURI).href);
    const chafa = await Chafa();
    const buf = await (await fetch(img.src)).arrayBuffer();
    const asked = new URLSearchParams(location.search).get("style");
    // First load of a browser session shows fg-only ascii; later loads are random.
    let first = true;
    try { first = !sessionStorage.getItem("lain-seen"); sessionStorage.setItem("lain-seen", "1"); } catch { first = false; }
    const pick = STYLES[asked] ? Number(asked)
      : first ? STYLES.findIndex(([n]) => n === "fg-only ascii")
      : Math.floor(Math.random() * STYLES.length);
    const [name, options] = STYLES[pick];
    const { html } = await new Promise((ok, fail) =>
      chafa.imageToHtml(buf, { width: COLS, height: ROWS, ...options }, (e, d) => (e ? fail(e) : ok(d))));
    el.innerHTML = `<pre role="img" aria-label="Serial Experiments Lain, rendered as ASCII">${html}</pre>`;
    el.dataset.style = `${pick}: ${name}`;
    el.dataset.ascii = "done";
  } catch (err) {
    delete el.dataset.ascii;
    console.warn("chafa-wasm render failed, keeping the original image", err);
  }
};
render();
document.addEventListener("nav", render);
</script>

<small>Image: [*Serial Experiments Lain*](https://en.wikipedia.org/wiki/Serial_Experiments_Lain) (1998) </small>

> [!custom] COMM 2003  
> History of Interactive Media and Games  
> Dr. Martin Roberts, [Communications Media Department](https://www.fitchburgstate.edu/academics/academic-schools/school-arts-and-sciences/communications-media-department), [Fitchburg State University](https://fitchburgstate.edu)  
> Winter 2027, 3 credits, Online Accelerated
>
> Tue 22 Dec 2026 -- Tue 12 Jan 2027 (3 weeks). NO CLASS Fri 1 Jan 2027 (New Year's Day)  
> Office hrs: TBA ([Zoom](https://zoom.us/j/6720382354)) \| [Syllabus (PDF)](pdf/syllabus.pdf) \| [Readings (zip, Blackboard login)](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900391_1)\
> [<i class="fa-solid fa-envelope" role="img" aria-label="Email"></i>](mailto:mrober40@fitchburgstate.edu) \| [<i class="fa-brands fa-mastodon" role="img" aria-label="Mastodon"></i>](https://merveilles.town/@dokoissho) \| [<i class="fa-brands fa-github" role="img" aria-label="GitHub"></i>](https://github.com/mroberts1/fsu-interactive-media-wi27)

## Overview

This course examines the history and historiography of interactive media. Students will explore what interactivity has been, is and might become. This class provides a wide-ranging history of the uses, effects and design of interactive media from their beginnings to the present. Students will study the history of the functions and forms of interactive systems thereby better equipping them as users as well as potential designers of interactive media. This course is required for majors and for game design majors. ART. Prerequisite(s): ENGL 1100

## Objectives

After taking the course, students will have acquired a comprehensive understanding of the origins and history of interactive media, including:

- the concept of interactivity itself and related concepts
- early mainframe-based interactive games
- interactive fiction and hypertext
- the origin and history of chatbots, from the Turing Test to today's AI agents
- text-based virtual communities on bulletin-board systems (BBS) and the internet
- graphics-based worlds and games
- immersive environments as social spaces
- avatars as a representation of the online self
- contemporary nostalgia for the early internet and web

## Reading Assignments

PDF copies of all course reading assignments will be available on Blackboard (not on the web syllabus, for copyright reasons). Please download these from Blackboard and keep easily available in a folder on your desktop.

A [zip file containing the PDF readings](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900391_1) is available for download on Blackboard (login required).

## Recommended Films

- [*The King of Kong: A Fistful of Quarters*](https://letterboxd.com/film/the-king-of-kong-a-fistful-of-quarters/) (Seth Gordon, 2007)
- [*TETRIS: From Russia With Love*](https://youtu.be/6ohCy4ktA5w) (Magnus Temple, 2004)
- [*LIFE 2.0*](https://drive.google.com/file/d/1yGMe4qI1jQ4aGn_5epNQsXPUYku-rC7A/view?usp=sharing) (Jason Spingarn-Koff, 2010)
- [*100 Yen: The Japanese Arcade Experience*](https://youtu.be/7Fmq0B2HhpA) (Brad Crawford, 2012)
- [*We Met in Virtual Reality*](https://drive.google.com/file/d/1okljLb6ep5rCWqUguvUAebqbYnDefu-S/view?usp=sharing) (Joe Hunting, 2022)

## Class Format

> [!custom] How the course works
> 1. The course lasts three weeks.
> 2. Each week begins on a **Tuesday** (12/22/26, 12/29/26, 01/05/27) and runs until the following **Monday**. The last day of class is Tuesday 01/12/27.
> 3. Each week has three sections, which start on Tuesday, Thursday, and Saturday.
> 4. Each of these sections has its own reading assignments (or sometimes screening).
> 5. Every Tuesday, Thursday, and Saturday, I will post a short Agenda item on Blackboard and the web syllabus. This is meant to provide a starting point for discussion of the reading assignments for the section in question.
> 6. The reading schedule is intensive. It's important to keep up, otherwise you will quickly fall behind.
>     - Readings/screenings listed under Tuesday need to be completed by that day
>     - Readings/screenings listed under Thursday need to be completed by that day
>     - Readings/screenings listed under Saturday need to be completed by that day

## Assignments & Evaluation

**Response post** (Discord, weekly, 9 required: 100-250-word response to reading/screening assignments): 30%\
Weekly assignments consist of a **minimum** of 3 short contributions to the discussion (100-250 words) each week, posted in the relevant forums on the course Discord server, responding to reading (or screening) assignments and/or the instructor's Agenda items. Active participation and responding to other people's posts is encouraged and will gain credit for this assignment.

**Commentary Paper** (1,000 words / 4 pages double-spaced; due at the end of each week of the course): 45%\
A response paper, not a formal critical analysis, responding in detail to at least one of the reading assignments for the week in question.

**Special Topic Paper** (1,000 words / 4 pages double-spaced; due Friday 15 January): 25%\
A short-format research paper analyzing any of the topics covered in the course in greater depth, with bibliography.

## Deadlines

| Date               | Due                                                                              |
| ------------------ | -------------------------------------------------------------------------------- |
| Tue 22 December    | Class begins                                                                     |
| Tue 29 December    | Week 1: 3 Response Posts (Discord), Commentary Paper #1 (Blackboard)             |
| Fri 1 January 2027 | NO CLASS (New Year's Day)                                                        |
| Tue 5 January      | Week 2: 3 Response Posts (Discord), Commentary Paper #2 (Blackboard)             |
| Tue 12 January     | Week 3: 3 Response Posts (Discord), Commentary Paper #3 (Blackboard). Class ends |
| Fri 15 January     | Special Topic Paper (Blackboard)                                                 |

See [[w1-commentary|W1: Commentary #1]].

## Schedule

### Week 1

#### Tuesday 22 December

**Introduction: Sadly, the Future is No Longer What It Was**

Agenda: [[w1a-intro|W1a Introduction]]

Leyland Kirby, [*Sadly, the future is no longer what it was*](https://leylandkirby.bandcamp.com/album/sadly-the-future-is-no-longer-what-it-was-limited-edition)

Watch:

"Introducing Skydive in ChatGPT: Use your computer at the speed of thought" (OpenAI)

![](https://youtu.be/suIHOhNhgao)

"Introducing Nora, from Nuance Labs" (Nuance Labs)

![](https://youtu.be/x_U7etyRWhM)

- [Skydive](https://openai.com/index/meet-skydive/)
- [Nuance Labs](https://www.nuancelabs.ai/)
- [John Robinson](https://x.com/johnrobinsn), "[Realtime Talking Avatar on an M5 Macbook](https://www.storminthecastle.com/posts/avatar-voice-mac/)"

#### Thursday 24 December: Turing Test

Agenda: [[w1b-turing-test|W1b Turing Test]]

- Sarah Ciston et al., "[Please Go On: An Introduction](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900032_1)", in [*Inventing ELIZA: How The First Chatbot Shaped the Future of AI*](https://direct.mit.edu/books/oa-monograph/6171/Inventing-ELIZAHow-the-First-Chatbot-Shaped-the)
- [*Finding ELIZA*](https://findingeliza.org/)
- [*ELIZAGEN: The Genealogy of ELIZA*](https://elizagen.org/index.html)
- Talk to [ELIZA](https://eliza.187-127-250-32.sslip.io/)

#### Saturday 26 December: Desktop

Agenda: [[w1c-desktop|W1c Desktop]]

Read:

- Vannevar Bush, "[As We May Think](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900037_1)" ([web version](https://blackboard.fitchburgstate.edu/ultra/courses/_112507_1/document/_3912733_1))
- Jeremy Reimer, "[A History of the GUI](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900033_1)"
- Gary Wolf, "[The Curse of Xanadu](https://www.wired.com/1995/06/xanadu/)" (*WIRED*, June 1995) ([web version](https://blackboard.fitchburgstate.edu/ultra/courses/_112507_1/document/_3912735_1))
- [Project Xanadu](https://xanadu.com/)

Watch:

"1968 'Mother of All Demos' by SRI's Doug Engelbart and Team" (SRI)

![](https://youtu.be/UhpTiWyVa6k)

 [Full version](https://youtu.be/UhpTiWyVa6k) (1 hr 40 mins, remastered)

"What Happened to Project Xanadu? Why Ted Nelson's Hypertext Disappeared" (Gill Pratt)

![](https://youtu.be/HVjIewh245A)

---

### Week 2

#### Tuesday 29 December: Dynabook

Agenda: [[w2a-dynabook|W2a Dynabook]]

- Brian Merchant, [Strong-ARMed](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900035_1) (*The One Device: The Secret History of the iPhone*, ch. 8)
- Alan Kay, [A Personal Computer for Children of All Ages](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900031_1) (1972)
- Alan Kay, [Afterword: What is a Dynabook?](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900030_1)

#### Thursday 31 December: Adventure

Agenda: [[w2b-adventure|W2b Adventure]]

Nick Montfort, excerpts from *Twisty Little Passages*:

- "[Adventure and Its Ancestors](pdf/nick-montfort-adventure.pdf)" (ch. 3)
- "[Zork and other Mainframe Works](pdf/nick-montfort-zork.pdf)" (ch. 4)
- Lebling, P. David, Marc S. Blank, and Timothy A. Anderson, “[Zork: A Computerized Fantasy Simulation Game](https://mud.co.uk/richard/zork.htm)” (*IEEE Computer*, April 1979, pp. 51–59)
- Watch: [*Black Mirror: Bandersnatch*](https://myflixerz.to/watch-movie/black-mirror-bandersnatch-19381.5349295) (Netflix, 2018)
- [Play Zork](https://iplayif.com/?story=http%3A%2F%2Fwww.ifarchive.org%2Fif-archive%2Fgames%2Fzcode%2Fzdungeon.z5)

#### Friday 1 January 2027

NO CLASS (New Year's Day)

#### Saturday 2 January: Arcade

Watch:

- [*The King of Kong: A Fistful of Quarters*](https://letterboxd.com/film/the-king-of-kong-a-fistful-of-quarters/) (Seth Gordon, 2007)
- [*100 Yen: The Japanese Arcade Experience*](https://youtu.be/7Fmq0B2HhpA) (Brad Crawford, 2012)

![](https://youtu.be/7Fmq0B2HhpA)

"Arcade Ambience 1981 (Arcade sounds)" (Andy Hofle)

![](https://youtu.be/DXzioeBmPCQ)

Read:

- Andy Hofle, [Arcade Ambience](https://arcade.hofle.com/)

---

### Week 3

#### Tuesday 5 January: Hypercard

- [Myst](https://cyan.com/games/myst/)

"How Myst Almost Couldn't Run on CD-ROM," *War Stories* (Ars Technica)

![](https://www.youtube.com/watch?v=EWX5B6cD4_4)

**Activity**  
- [Play online](https://mystonline.com/en/)

#### Thursday 7 January: Virtual Communities

- Dibbell, Julian. "[A Rape in Cyberspace.](https://www.juliandibbell.com/texts/a-rape-in-cyberspace)" *The Village Voice*, December 21, 1993
- Chip Morningstar and F. Randall Farmer, "[The Lessons of Lucasfilm's Habitat](https://web.stanford.edu/class/history34q/readings/Virtual_Worlds/LucasfilmHabitat.html)" (in *Cyberspace: First Steps*, edited by Michael Benedikt, MIT Press, 1991, pp. 273-300)
- Try LambdaMOO [How to connect](https://faculty.cc.gatech.edu/~asb/teaching/oc/19/lambda.html)
- Joanne McNeil, - [Chapter 2](https://blackboard.fitchburgstate.edu/webapps/blackboard/execute/displayIndividualContent?course_id=_112507_1&content_id=_3900396_1), [*Lurking: How A Person Became A User*](https://us.macmillan.com/books/9781250785756/lurking):
- Watch: [*LIFE 2.0*](https://drive.google.com/file/d/1yGMe4qI1jQ4aGn_5epNQsXPUYku-rC7A/view?usp=sharing) (documentary about *Second Life*)

#### Saturday 9 January: Web

Read:

- Chris Kelty, selected chs. from *The Internet We Could Have Had*

Watch:

"The early internet is breaking - here's how the World Wide Web from the 90s on will be saved" (Quartz)

![Saving the early web](https://youtu.be/2LzyRcLJdlg)

"You Should Check Out the Indie Web" (You've Got Kat)

![The Indie Web is Awesome](https://youtu.be/rTSEr0cRJY8)

Check out:

- [neocities](https://neocities.org/)

### Week 4

#### Tuesday 12 January: Virtual Realities

Read:

- [*We Met in Virtual Reality*](https://drive.google.com/file/d/1oI5WljI6qF22xR0YXZxH5Uu_DAmdb4WO/view?usp=sharing) (watch the documentary via Google Drive)
- [Joe Hunting](https://x.com/Joeahunting)
- [Hyperallergic article](https://hyperallergic.com/749447/we-met-in-virtual-reality-review/)
- "[The Backroom of Virtual Bonds with Joe Hunting](https://koozarch.com/interviews/the-backroom-of-virtual-bonds-with-joe-hunting)" (interview, 28 July 2026)

Watch:

*We Met in Virtual Reality*, official trailer (HBO)

![](https://youtu.be/UMBxESl38o0)

---

## Policies

### Late Policy

Late assignments will lose 1/2 of a grade per day, beginning at the end of class and including weekends and holidays. This means that a paper, which would have received an A if it was on time, will receive a B+ the next day, B- for two days late, and so on. Time management, preparation for our meetings, and timely submission of your work comprise a significant dimension of your professionalism. As such, your work must be completed by the beginning of class on the day it is due. If you have a serious problem that makes punctual submission impossible, you must discuss this matter with me before the due date so that we can make alternative arrangements. Because you are given plenty of time to complete your work, and major due dates are given to you well in advance, last minute problems should not preclude handing in assignments on time.

---

### Mandatory Reporter

Fitchburg State University is committed to providing a safe learning environment for all students that is free of all forms of discrimination and harassment. Please be aware all FSU faculty members are "mandatory reporters," which means that if you tell me about a situation involving sexual harassment, sexual assault, dating violence, domestic violence, or stalking, I am legally required to share that information with the Title IX Coordinator. If you or someone you know has been impacted by sexual harassment, sexual assault, dating or domestic violence, or stalking, FSU has staff members trained to support you. If you or someone you know has been impacted by sexual harassment, sexual assault, dating or domestic violence, or stalking, please visit <http://fitchburgstate.edu/titleix> to access information about university support and resources.

---

### Health

[Health Services](http://www.google.com/url?q=http%3A%2F%2Fwww.fitchburgstate.edu%2Foffices-services-directory%2Fhealth-services%2F&sa=D&sntz=1&usg=AFQjCNEw5V0i0hL5DVO5b43gejNNaAt4ig)

Hours: Monday-Friday 8:30AM-5PM Location: Ground Level of Russell Towers (across from the entrance of Holmes Dining Hall) Phone: (978) 665-3643/3894

[Counseling Services](http://www.google.com/url?q=http%3A%2F%2Fwww.fitchburgstate.edu%2Foffices-services-directory%2Fcounseling-services%2F&sa=D&sntz=1&usg=AFQjCNEYiS4EmSvWerpp2bKr5lTpouPuqQ)

The Counseling Services Office offers a range of services including individual, couples and group counseling, crisis intervention, psychoeducational programming, outreach programs, and community referrals. Counseling services are confidential and are offered at no charge to all enrolled students. Staff at Counseling Services are also available for consultation to faculty, staff and students. Counseling Services is located in the Hammond, 3rd Floor, Room 317.

[Fitchburg Anti-Violence Education (FAVE)](http://www.google.com/url?q=http%3A%2F%2Fwww.fitchburgstate.edu%2Foffices-services-directory%2Ffitchburg-anti-violence-education%2F&sa=D&sntz=1&usg=AFQjCNFi5qy-wunMxX-hoWbA9YwT8aa4Ig)

FAVE collaborates with a number of community partners (e.g., YWCA Domestic Violence Services, Pathways for Change) to meet our training needs and to link survivors with community based resources. This site also features [resources](http://www.google.com/url?q=http%3A%2F%2Fwww.fitchburgstate.edu%2Foffices-services-directory%2Ffitchburg-anti-violence-education%2Ffitchburg-anti-violence-education-resources%2F&sa=D&sntz=1&usg=AFQjCNF9KZ2O1AvPMLJTHdNg1DfmYYtgog) for help or information about dating violence, domestic violence, sexual assault and stalking. If you or someone you know is in an abusive relationship or has been a victim of sexual assault, there are many places to go for help. Many can be accessed 24 hours a day, seven days a week, 365 days a year. On campus, free and confidential support is provided at both Counseling Services and Health Services.

### Community Food Pantry

Food insecurity is a growing issue and it certainly can affect student learning. The ability to have access to nutritious food is incredibly vital. The Falcon Bazaar, located in Hammond G 15, is stocked with food, basic necessities, and can provide meal swipes to support all Fitchburg State students experiencing food insecurity for a day or a semester.

The university continues to partner with Our Father's House to support student needs and access to food and services. All Fitchburg State University students are welcome at the Our Father's House Community Food Pantry. This Pantry is located at the Faith Christian Church at 40 Boutelle St., Fitchburg, MA and is open from 5-7pm. Each "household" may shop for nutritious food once per month by presenting a valid FSU ID.

---

### Academic Integrity

The University "Academic Integrity" policy can be found online at [http:// www.fitchburgstate.edu/offices-services-directory/office-of-student-conductmediation-education/academic-integrity/.](http://www.fitchburgstate.edu/offices-services-directory/office-of-student-conduct-mediation-education/academic-integrity/) Students are expected to do their own work. Plagiarism and cheating are inexcusable. Any instance of plagiarism or cheating will automatically result in a zero on the assignment and may be reported to the Office of Student and Academic Life at the discretion of the instructor.

Plagiarism includes, but is not limited to: - Using papers or work from another class. - Using another student's paper or work from any class. - Copying work or a paper from the Internet. - The egregious lack of citing sources or documenting research.

*If you're not clear on what is or is not plagiarism, ASK. The BEST case scenario if caught is a zero on that assignment, and ignorance of what does or does not count is not an excuse. That being said, I'm a strong supporter of* [*Fair Use*](https://en.wikipedia.org/wiki/Fair_Use) *doctrine. Just attribute what you use--and, again, ASK if there's any doubt.*

### Americans With Disabilities Act (ADA)

---

If you need course adaptations or accommodations because of a disability, if you have emergency medical information to share with the instructor, or if you need special arrangements in case the building must be evacuated, please inform the faculty member as soon as possible.

---

### Technology

At some point during the semester you will likely have a problem with technology. Your laptop will crash; your iPad battery will die; a recording you make will disappear; you will accidentally delete a file; the wireless will go down at a crucial time. These, however, are inevitabilities of life, not emergencies. Technology problems are not excuses for unfinished or late work. Bad things may happen, but you can protect yourself by doing the following:

- Plan ahead: A deadline is the last minute to turn in material. You can start---and finish---early, particularly if challenging resources are required, or you know it will be time consuming to finish this project.

- Save work early and often: Think how much work you do in 10 minutes. I auto save every 2 minutes.

- Make regular backups of files in a different location: Between Box, Google Drive, Dropbox, and iCloud, you have ample places to store and backup your materials. Use them.

- Save drafts: When editing, set aside the original and work with a copy.

- Practice safe computing: On your personal devices, install and use software to control viruses and malware.

---

### Grading

Grading for the course will follow the FSU grading policy below:

| Grade | Letter  | Percent |
| ----- | ------- | ------- |
| 4.0   | A       | 95-100  |
| 3.7   | A-      | 92-94   |
| 3.5   | A- / B+ | 89-91   |
| 3.3   | B+      | 86-88   |
| 3.0   | B       | 83-85   |
| 2.7   | B-      | 80-82   |
| 2.5   | B- / C+ | 77-79   |
| 2.3   | C+      | 74-76   |
| 2.0   | C       | 71-73   |
| 1.7   | C-      | 69-70   |
| 1.5   | C- / D+ | 67-68   |
| 1.3   | D+      | 64-66   |
| 1.0   | D       | 60-63   |
| 0.0   | F       | 0-59    |

---

### Academic Resources

[Writing Center](http://www.fitchburgstate.edu/offices-services-directory/tutor-center/writing-help/)

[Academic Policies](http://catalog.fitchburgstate.edu/content.php?catoid=13&navoid=851)

[Disability Services](http://www.fitchburgstate.edu/offices-services-directory/disability-services/)

[Fitchburg State Alert system for emergencies, snow closures/delays, and faculty absences](https://www.getrave.com/login/fitchburgstate/)

[University Career Services](http://www.fitchburgstate.edu/offices-services-directory/career-counseling-and-advising/careerservices/)
