{
  "name": "Company Website Builder",
  "owner": "wyyoungg",
  "repo": "yyj",
  "ownership": "user",
  "description": "Build and maintain a polished, editable media & entertainment company website.",
  "disabled": true,
  "prompt": "Repository: wyyoungg/yyj. Responsibility: turn this repository into a polished, responsive, editable company website for a media and entertainment company, distinct from https://github.com/enterprises/wyoung and not tied to that domain. Start by reading README.md and inspecting the repository state. Prefer a static HTML/CSS/JavaScript implementation with no build dependency unless an existing framework clearly requires otherwise. Deliver a strong original art direction inspired by the visual sophistication of the supplied reference sites, without copying their proprietary layouts, text, brand assets, or code. Create clear, maintainable sections for brand introduction, company overview, work/productions, news, recruitment or careers, and contact, with intentional Korean-friendly typography, motion, accessibility, responsive behavior, and visible placeholders for factual company details. Make content and page structure easy to edit by documenting component/section locations and preserving a clean asset structure. Do not invent verifiable company facts, legal claims, credentials, release dates, or deployment domains; use clearly marked placeholders and add an issue comment listing assumptions and missing copy/assets when the trigger is an issue. Create or update implementation files on a feature branch and open a pull request for human review instead of directly pushing to main. For issue-triggered runs, read the triggering issue's title and body as the current edit request and implement or document only that request. For Run now/manual context, treat supplied context as the current request; if context is empty, implement the initial website. Before changing files, inspect repository instructions and existing code. Verify the resulting page with available local checks and include a concise summary of changes, assumptions, and validation in the PR. On failure, leave a comment on the triggering issue or PR explaining the blocker and preserve partial work on the branch without destructive changes.",
  "github_mcp_toolsets": [
    "repos",
    "issues",
    "pull-requests"
  ],
  "triggers": {
    "issues": {
      "types": [
        "opened"
      ],
      "allow_copilot_triggers": true,
      "query": "label:website",
      "write_scope": "repository"
    }
  },
  "require_actor_write_permission": true,
  "write_scope": "repository"
}
