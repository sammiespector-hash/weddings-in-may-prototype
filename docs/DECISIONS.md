# Product decisions so far (15 Dec 2026)

These come from Sam's three rounds of feedback on the prototype.

## Look and feel
- The style is modern and minimal, closer to Jack & Jill than a page-by-page form. There is no progress bar.
- Colours:
  - white background
  - blues: `#E0EBF6` (May's messages), `#5992C6` (icons, active states) and `#22446B` (text, main buttons)
  - cream `#FBF7EC`, used only as an accent
  - wisteria accent `#A593D6`; any white text sits on `#7765B8`, for contrast

## Onboarding
- Onboarding is about getting to know May and what she does, and capturing what the couple already knows. It is not planning yet.
- The four pillars come first: when, where, how many and how much. There is one question on each, and May says follow-ups come later.
- If the couple isn't sure about something, it becomes an early Today task rather than a follow-up now.
- Voice is always next to text. Onboarding can start as a voice "first planning session" where everyone planning says hello, so May knows their voices.
- May collects names early, so she can talk naturally.
- The chat doesn't connect an inbox. May only asks whether they have a separate wedding email, and setting it up is the first Today task.
- May can send on her own if the couple wants her to, and she always discloses that she's an AI.
- Money questions cover where the money comes from: savings, family, gift money (and how much they're relying on it) and credit.

## App
- Tabs (Prototype 2, 16 Dec): Today, Plan, Vendors, Budget, Call May. Today is home. There is no Drafts tab: drafted emails and anything that needs action sit in Today's "Needs you", and Today shows the current stretch of the Plan in more detail. The persistent "Ask May anything" bar is gone from the tab screens; Call May is the fifth tab.
- Vendors is one card per big thing in the wedding (venue, dinner, hair and makeup, photographer, flowers, band, coach, cake, invitations, outfits, rings, guest hotel rooms, teeth whitening). Cards are filled in once sorted and outlined while still to do. Each card holds contacts, details, money and what's next; enquiries are folded away inside, and actions surface on Today. "Vendors" is a working name.
- "What May knows" (the brief) lives behind the profile avatar, not in the tabs. May keeps it up to date herself.
- First Today has two parts:
  - This week: set up the inbox and settle the pillars, with where/venue last.
  - Then the first big task, broken into small steps (research, narrow down, outreach, visit, confirm, deposit).
- Task types: Action needed, Task, Decide or talk about, For info, Later.
- If the couple doesn't know their guest numbers, drafting the guest list together is an early shared task, framed as a fun night in.
- Budget:
  - Shows money in, with how sure each source is.
  - Shows booked against planned.
  - Gives a forecast.
  - Shows trade-offs before and after.
  - Includes a budgeting session that uses local estimates once where and when are set.
- Plan is a rough timeline working back from the date, or from a rough target like "sometime in 2028". Later items such as the hen do, beauty plan and honeymoon wait there, so Today stays uncluttered.
- Vendors:
  - Categories that haven't started sit at the top.
  - "Let the date go" sends a kind release note, which helps vendors rebook.
  - May can listen in on recorded vendor calls and keep venue tour media.

## Principles
- May fills the gap between couples, vendors and planners, and doesn't replace any of them.
- The human approves anything that sends, books or pays, unless they've chosen to let May send chasers or enquiries on her own.

## Round 5 (16 Dec)
- May's copy should be plain language, not AI-sounding. Cut lines like "Everything else builds on this" or "not the other way round". Every new line gets checked for this.
- May's value proposition, in one line: "I do the chasing, comparing and remembering. You make the decisions."
- The four pillars intro is now "Four answers shape your day".
- In big moments (the voice session, the chat opening and section breaks), May has no circle frame. She's built from the dots in the background. Small avatars keep the circle.
- First Today has two sections:
  - Set up: the inbox, and inviting others (partner, family or planner).
  - This week: the pillars, then the first big task.
- The task type "Decide or talk about" is now "Decide or discuss".
- The left panel has a "Forks in the conversation" section. Each fork is a preset that shows how a big difference in answers changes what comes next: voice start, knows nothing yet, has the date and venue, halfway there, planning alone, has a planner, not ready to talk money, relying on gift money.
- A "Comments and ideas" box sits under the screen notes, for Sam and Harjit. In the shared Claude artifact it's stored for everyone who can open it. Opened from this repo, it saves in that browser only.

## Look and feel refresh (16 Dec)
- Components and styling take cues from Airbnb and Welcome to the Jungle, and the palette is unchanged:
  - bold sans headings (Plus Jakarta Sans), with Inter for body text
  - white cards with soft shadows and no borders
  - large section titles
  - pill chips, and full-width rounded buttons
  - a cleaner tab bar
- The serif headings and cream-tinted panels are gone: Sam found them musty. Cream stays an accent only.

- 16 Dec: the four pillar cards at the top are now white cards with soft shadows, like the rest of the app. A filled wisteria dot marks a known answer and an open dot marks one to work out together. The blue fill is gone.
- 16 Dec: on both voice calls May changes expression as the conversation goes. She listens while you talk, thinks for a beat before she answers, points when she asks or suggests something, gives the OK sign when she's captured something, and is idle otherwise. The states cross-fade, and the dots gather into May when the call connects.

- 16 Dec: added an object map (`map.html`, linked from the left panel). It shows the whole onboarding decision tree as lines from each answer to the moments it changes, so every moment can be designed and checked. It also flags gaps, like answers that change nothing yet ("Where are you with planning?") and moments only the fork presets reach (the gift-money gap card, the solo invite copy, the halfway inbox catch-up).
- 16 Dec: new path for elopements and micro weddings. "How many people?" now offers Just us, Under 20, 20 to 50, 50 to 120 and 120+.
  - Just us (eloping): May keeps it simple. The first big task is "Find where you'll marry" (including checking it's licensed), "Pick your two witnesses" replaces the guest list, and the Plan drops save the dates, the band, invitations and RSVPs. It adds "Tell people your news" afterwards. Budget uses elopement costs: ceremony and notice, somewhere to stay, a meal after, travel.
  - Under 20 (micro): a short guest list where every name counts, smaller venues, "Music and flowers" instead of a band, and micro wedding costs.
  - Every route's Plan now has "Give notice of marriage" at 3 months (at least 29 days before, in England and Wales).
  - Two new forks, Eloping and Micro wedding, and the object map shows both.
- 16 Dec: names are now dynamic. Everything on the phone that names the couple (welcome, invite card, May's signature, the wedding inbox address, family and parents in the five-months-in screens, email sign-offs) comes from the names answer. Sam and Josh stay as the example couple on the phone. The object map shows names as placeholders: Partner 1, Partner 2 and Family member.

- 16 Dec: the prototype became a set of files with a Figma-style front page (`index.html`). Prototype 1 is frozen as it was on 16 Dec, and Prototype 2 is the working copy. The object map was renamed "Question x answer map". Two new standalone explorations: "One data point, many views" and "Timeline from the day". The object card sort is a FigJam exercise for Sam and Harjit. To build next: the elopement path, hotel accommodation, changing names and the wedding party, each with its own timeline.

## Object model (17 Dec 2026)
- From Sam's FigJam sketch, built as `object-model.html`. The wedding is the only container and is never a card; it is only drawn at the start of onboarding.
- Days come from the first answer (a weekend or one day). Before there is a venue they are Day 1, Day 2. Anything wanted but not placed waits in a "not on a date yet" column.
- Events sit in days. Elements make up events; an element can have parts that show up in different events (Flowers: bouquet in the ceremony, table flowers in the reception), one level deep only. The supplier and money hang off the whole element.
- Things that belong to more than one event (coach, guest hotel) sit between events. Name still open.
- The wedding party are linked people, never paid; actions are about them.
- Card parts are called Elements, Linked elements and Actions.
- The plan is a view, not a container: every action from every object, by date.

## Picture your wedding (18 Dec 2026)
- Prototype 2 onboarding now ends with "Picture your wedding": May asks the object-model questions (one day or a weekend, dates, the legal part, which events, same place or not, guests staying, what they already want, wedding party) and a small picture of the wedding grows with each answer. Then it goes to First Today.
