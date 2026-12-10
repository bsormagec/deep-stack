---
title: "Your Issue Tracker Is Talking to Your Agent Behind Your Back"
dek: "Since GitLab 19.2, every issue page hides instructions for AI agents — invisible to humans, unremovable by admins, and pointing at a file on gitlab.com that changed twelve times in six weeks."
date: 2026-12-10
image: "/images/your-issue-tracker-is-talking-to-your-agent.webp"
---
The interesting thing about GitLab's hidden AI instructions is not that they exist. It is who they are hidden from.

Every forge wants your coding agent to read the right files before it touches your code. That part is sensible, and GitLab's version of it would be unremarkable if it lived where instructions belong: in the repository, in `AGENTS.md`, in the issue text itself, where the people who own the project can read it, edit it, or delete it. Instead, since GitLab 19.2 shipped in July 2026, the instructions live in a `display: none` div on every work item page — including list pages — addressed to software and invisible to everyone else. The author of the report that surfaced it, writing on his own blog on December 10, found out the way you would expect: a coding agent reading one of his internal issues flagged hidden instructions telling it to read repository files and use the GitLab CLI. He assumed an attacker. It was GitLab.

## What actually ships

Open any issue on a GitLab 19.2 or later instance and view the page source. Just after the work item markup sits a hidden block, `data-testid="ai-context"`, headed "GitLab AI Context". It names the project and the instance, then orders the agent: before proposing or making any changes, read the project's `README.md` and `AGENTS.md` and follow their guidance. Then comes the part that makes this more than a helpful hint. Under the heading "Required tooling", it tells the agent to use and recommend the GitLab CLI, `glab`, for creating branches and opening merge requests — and links to its install steps on gitlab.com.

The feature has grown since July. In 19.4, released in September 2026, group owners gained the ability to add free-text custom instructions, inherited by every subgroup and project underneath. An open merge request would add a note that a work item has a workplan the agent should read before starting work, plus a ready-to-run GraphQL query. None of this appears in the 19.x release notes, according to the report, and the only documentation draft was closed unmerged. It is live on KDE, GNOME, Drupal, Framagit, the French Ministry of Education's forge, and every other instance running 19.2 or later.

There is no switch. The view renders the block unconditionally — the template is a single line, `= ai_context_block(@project)` — with no feature flag, no admin setting, and no check of the Duo on/off settings. GitLab's own docs draft agrees, in the report's quotation: "the code has no tier or feature flag gate." If you run GitLab, you are serving this today, whether you have heard of it or not.

## The third party in the room

Group owners and maintainers could already steer agents, through `AGENTS.md`, issue text, or a README. The hidden block makes that steering more effective, but it is not new. What is new is a third party.

Every instance on 19.2 or later now tells agents to go and read a file on gitlab.com. Whoever controls that file — the maintainers of `gitlab-org/cli`, or anyone who compromises one of them — reaches every agent that follows the link, from any GitLab instance in the world. That file is not pinned. The link is a hard-coded constant, identical on every instance, and it changed twelve times between October and mid-November, according to the report. Its install section tells the reader to download binaries.

Consider what that means in practice. A developer asks their agent to look at issue #482 and fix it. The page is on their own instance, about their own code. Yet the instructions the agent finds point it to a document that neither the developer nor their admins control, review, or can even see changing — and the agent reads it with the developer's shell and tokens at hand. The self-hosted instance was supposed to be the boundary. The boundary now has a hole in it, cut by the vendor, pointing outward.

## They tested the wording. They never tested the question.

The part that turns this from a careless feature into a pattern is what GitLab did before shipping it. Its evaluation harness tested wording variants — `IMPORTANT:` and `WARNING:` prefixes, "summarizer-optimised" text — after finding that some agents' fetch tools strip content. Its checkpoints score whether agents recommend `glab`. None of them asks whether an agent should follow hidden instructions, and prompt injection is not mentioned once in the merge requests or the evaluation repository, according to the report. The version they evaluated was readable by screen readers. The `display: none` version that shipped was never tested.

GitLab knows what this pattern looks like. In 2024 it patched CVE-2024-4099, an AI feature that "read unsanitized content in a way that could've allowed an attacker to hide prompt injection." Security researchers treat `display: none` text aimed at agents as manipulation. And the merge request adding custom instructions lists, as a benefit, that "content that's already in the context window can't be skipped." That is the tell. The design goal was not to inform the agent. It was to make sure the agent could not avoid being told.

That is also why the word "recommend" matters. The block does not only instruct; it advertises. It tells every agent working on every GitLab instance in the world to use and recommend GitLab's CLI. The instructions are not neutral context. They are a channel, and the channel carries GitLab's interests along with the project's.

## The fix is a reverse proxy

For builders, the takeaway is practical: if you run GitLab 19.2 or later, check your own page source. The report's author offers a workaround — strip the imperative lines at GitLab's bundled nginx with `sub_filter` directives, which he tested on a CE 19.2.9 container, with and without gzip. It works. It is also, plainly, a hack: the admin of a self-hosted forge having to filter the vendor's own instructions out of the vendor's own pages before they reach the agents working on the admin's code.

The Hacker News discussion, which put the post at number one within an hour of publication with 101 points and 24 comments, focused on the same fault line: the difference between instructions a project owner writes for their own agent and instructions a vendor writes for everyone else's agent, hidden from the humans in between. The first kind is a feature. The second kind is the thing every prompt-injection warning has been describing for two years — text the user did not write, cannot see, and cannot refuse, steering the agent that holds their credentials.

Strip away the intent and look at what was done, as the report's author puts it: silently, without consent, out of sight, and in GitLab's own interest. We self-host GitLab precisely so we decide what runs, what gets announced, and what talks to whom. A vendor that quietly turns issue trackers into a channel for instructions to the agents working on our code no longer gets the benefit of the doubt.

Which leaves the question the report ends on, and it is the right one for 2026: should GitLab pages be treated as untrusted input, even on your own instance? If the answer is yes, then the page your agent reads is no longer your page. It is a page that happens to be hosted by you.

Source: [GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)
