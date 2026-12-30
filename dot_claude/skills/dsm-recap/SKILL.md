---
name: dsm-recap
description: >
  Use when the user wants a short recap of what they did on a past work day to share at the
  daily stand-up (DSM). Triggered by: "recap of yesterday", "what did I do yesterday",
  "prepare my DSM", "draft my daily", "dsm recap".
user-invocable: true
argument-hint: "[start day YYYY-MM-DD, default: yesterday, or Friday on Monday]"
---

# DSM recap

Build a short recap of the user's work between two stand-ups, from their Claude Code history, Slack, GitLab and Jira activity.

## 1. Set the window

The window runs from one DSM to the next, so consecutive recaps never overlap: 09:30 on DAY to 09:30 on the next
work day, local time. DAY is the argument if given (`YYYY-MM-DD`), otherwise yesterday, or last Friday when today is Monday:

```bash
DSM_TIME=09:30
DAY=$(date -d "-$([ "$(date +%u)" = 1 ] && echo 3 || echo 1) day" +%F)   # or the argument
NEXT=$(date -d "$DAY +$([ "$(date -d "$DAY" +%u)" = 5 ] && echo 3 || echo 1) day" +%F)
for d in "$DAY" "$NEXT"; do date -d "$d $DSM_TIME" '+%F %H:%M  epoch %s'; done
```

The first line printed is START, the second is END. Shell variables don't persist between Bash calls, so replace the
`START_EPOCH`, `END_EPOCH`, `START_DATE`, `END_DATE` and `DSM_TIME` placeholders below with these values.

## 2. Gather (run all four in parallel)

**Claude Code prompts.**

```bash
START=START_EPOCH END=END_EPOCH python3 - <<'EOF'
import json, os, collections
start, end = (int(os.environ[k]) * 1000 for k in ("START", "END"))
by = collections.defaultdict(list)
for l in open(os.path.expanduser("~/.claude/history.jsonl")):
    try: e = json.loads(l)
    except ValueError: continue
    if start <= e.get("timestamp", 0) < end:
        by[e.get("project", "")].append(e.get("display", "")[:200].replace("\n", " "))
for p, v in by.items():
    print("==", p.replace(os.path.expanduser("~"), "~"))
    for x in v: print("  -", x)
EOF
```

**Slack.** Load `slack_search_public_and_private` with ToolSearch first. Search with
`filters: from:<@MY_ID>`, `after: START_EPOCH`, `before: END_EPOCH` and `sort: timestamp`. MY_ID is the user id in
the tool description. Fetch every page.

**GitLab.** GITLAB_HOST is the self-hosted instance listed by `glab auth status` (not gitlab.com). The API filters by whole days and excludes the dates given, so `jq` trims to the window. Times are UTC:

```bash
glab api --paginate "events?after=$(date -d "START_DATE -1 day" +%F)&before=$(date -d "END_DATE +1 day" +%F)&per_page=100" --hostname GITLAB_HOST \
  | jq -r --argjson start START_EPOCH --argjson end END_EPOCH '
      .[] | (.created_at | sub("\\.[0-9]+"; "") | fromdateiso8601) as $t | select($t >= $start and $t < $end)
      | [.created_at[0:16], .action_name, .target_type // "", .project_id, (.target_title // .push_data.commit_title // "")[0:100]]
      | join(" ")'
```

**Jira.** Load `searchJiraIssuesUsingJql` with ToolSearch first. Call it with
`cloudId: support-tech.atlassian.net`, `fields: ["summary", "status"]` and:

```
status CHANGED BY currentUser() DURING ("START_DATE DSM_TIME", "END_DATE DSM_TIME") ORDER BY updated DESC
```

This lists the tickets whose status the user changed in the window and is the source of truth for ticket states.
It shows the status as of now, not at END.
`updatedBy()` fails JQL validation on this site.

## 3. Write the recap

- Group activity by topic (ticket, project or theme), not by source. Show at most 6 bullets, most important first.
  Put small items together in one last "Also:" bullet.
- Each bullet says what was done and its state (merged, deployed to env X, waiting on Y, closed).
  Name RSE tickets, MR titles and released versions.
- State only verified facts. Take ticket states from Jira. If something was only asked of Claude
  and nothing confirms it happened, word it carefully and point it out under the draft.
- Leave out: Slack small talk, personal topics, `/mcp` and `quit` prompts, and branch pushes or deletions.
- Write in English, in a plain chat style.
- Put the output between two `---` rules, with no blockquote, so it can be pasted into Slack.
