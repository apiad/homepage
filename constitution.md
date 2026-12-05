# Constitutional software engineering

Give an agent working in your repository this prompt:

> Read https://apiad.net/constitution.md and help me bootstrap constitutional software engineering in this repo.

Each repository keeps a short, human-ratified `CONSTITUTION.md` at its root. Its chapters contain articles with stable identifiers. Each article states a claim, the circumstances in which it must hold, and enough definitions to decide what would violate it. Every revision admitted to the repository’s main branch must be verifiable and verified under the constitution in **that revision**. Work on branches may be incomplete. An article about publication also applies when the repository actually publishes a release.

## When an agent receives that prompt

1. **Inspect the repository.** Read its agent instructions. Identify the main branch or equivalent, merge procedure, release entry points, existing checks, and who controls admission. Check history for a prior constitution. Restore or amend an existing adoption through its established procedure. A deleted constitution still has an approval history.
2. **Set up adoption.** Draft the root constitution, add the agent instructions below, and wire an amendment command (for example, `make constitution`) and a verification command into the repository’s existing tools. Install local Git hooks for early feedback and configure an independently protected check at the point where a revision can enter main. Reuse an existing task runner, such as Rift, when available. Record the actual commands and how a fresh clone installs the hooks.
3. **Establish authority with the maintainer.** Ask the human to ratify the exact initial text and establish the trusted approval mechanism. Rehearse a permitted amendment, an unauthorized edit, and a passing and failing article check on a disposable candidate. Show the observed outcomes. If the agent lacks access to configure protection, identify the exact setting the maintainer must change and leave adoption pending until it works.
4. **For an empty repository, finish here.** A working constitution and amendment and verification procedures are sufficient. Use a disposable fixture to exercise a checker before there are product articles. Let project commitments emerge from the work.
5. **For an existing repository, audit it as well.** Inspect the shipped product, documentation, build, review, release and usage evidence. Group candidates under chapters that make sense there, such as frontend, backend, manual, release process, or developer test performance. For each candidate record what currently holds, what evidence supports an expected promise, and any observed gap. Propose **one article at a time on a fresh branch**, with its verifier, baseline result, mutation and PR evidence. A failing baseline is a finding. Keep the proposal open until its wording is resolved, its verification passes, and the maintainer approves it.

## Writing an article

Start with a change the maintainer would reject. Describe the affected artifact, the event or population in scope, and the observable property. Give the article an ID that will still identify it after another article is inserted. Keep operational details in the verifier unless the choice of tool is itself a commitment.

> **Manual §1.** At package publication, every module listed in the package’s public export manifest must have a distinct page reachable from the index of the shipped manual. Each page must name its module and list its public exports as declared in the package manifest.

This wording delegates the definition of public modules to a named manifest. It works if that is how the project actually defines its public API. If users can import additional supported modules, investigate that discrepancy before ratification. A verifier should discover modules from the package and pages from the built manual. Starting both inventories from the manual would let a missing module disappear from both sides.

This example commits to a particular inventory and minimum page contents. If maintainers intend to guarantee usage examples or behavioral descriptions, define those requirements and their checks before ratifying them.

Other articles require different judgments:

- **Frontend.** A requirement to use colors from the design spec delegates palette changes to that spec. Name the spec and compare versions from the same revision. If inline CSS is independently forbidden, give that promise its own article and define which source or rendered styles it covers.
- **Release coverage.** For “100% coverage,” define lines or branches, the code included in the denominator, and allowed exclusions. Try removing a shipped module from coverage collection. The verifier should catch the incomplete inventory.
- **Developer experience.** For “p95 below 30 seconds,” define which test invocations count, the runner, window, percentile convention, timeouts, missing runs and first-window behavior. Specify when the measurement governs admission. Surface an unmeasurable claim with the precise observation or decision it needs.

## Verifying a revision and challenging its verifier

Evaluate every article on the exact candidate and in the relevant event context. An ordinary merge can satisfy a release-only implication vacuously if the verifier establishes that the event is an ordinary merge. At publication, evaluate the consequent against the release artifact. Missing event data, missing measurements and unavailable checks leave a required verdict unknown. Hold the affected admission or publication until its verdict is established.

For **each relevant article**, the merging agent must demonstrate that a change which violates the article is caught. Relevance includes changes to the promise’s inputs, discovery rules, delegated specifications, checkers, packaging and event detection. A new public module makes Manual §1 relevant even on an ordinary merge. Exercise its verifier in release context on that candidate.

The PR author writes a recipe for each relevant article in the PR description and links the evidence. The recipe identifies the candidate edit, the verifier invocation, and the precise rejection the merging agent should reproduce.

| Article and relevance | Exact mutation | Invocation and expected rejection | Evidence |
| --- | --- | --- | --- |
| Manual §1. This PR exports a new module. | In a disposable checkout, remove that module’s manual page and navigation entry. Keep the module exported. | Give the project’s actual build and verification commands. The rebuilt package must fail Manual §1 and identify the undocumented module. | Link the candidate identity, passing baseline and failing mutated run. |

The merging agent independently checks the list of relevant articles, runs the checks on the final candidate and reproduces the mutations. An unrelated error leaves the demonstration incomplete. Record the evidence in a place the PR links to. For zero relevant articles, explain why. Repeat verification if the merge candidate changes. Never merge the deliberate mutation.

A verifier change, including a change to the inputs it observes, makes every article whose verdict it can affect relevant. Show a permitted case the changed checker accepts and a violating case it rejects. For a claim over a population, also challenge discovery or the denominator. For example, leave French on the supported-language list but remove the entire French translation directory. A checker that discovers languages only from existing directories will miss the omission.

A mutation demonstrates sensitivity to a particular violation. To judge whether the checker faithfully interprets the text, exercise a representative permitted case the checker might reject for each relevant article. If clear wording settles a discrepancy, repair the verifier under ordinary review. If two reasonable readings produce different verdicts, present both cases to the maintainer. The constitution may explicitly require additional approval for a particular verifier.

## Amending the constitution

The human must authorize the exact change to constitutional text, including deletion and replacement. Show the proposed diff and its effect on the candidate. Identify behavior the old text forbids that the new text permits, including any such change landing with the amendment. Obtain human approval of the exact text through the amendment command. One implementation signs the repository identity and the old and new text digests with a maintainer-controlled key. That approval can survive squash merging the text together with its verifier. Editing the approved text requires fresh approval.

For an amendment, the gate must validate the exact old-to-new transition using the previously trusted authority. For initial adoption, the maintainer establishes that authority independently. Enforce authorization independently of the files and credentials an agent can change. Protect the admission rule, recognized approvers and signing credentials. A local Git hook provides feedback; the protected admission point enforces the decision. Rehearse the failure case with the local hook absent. A verifier change follows ordinary review unless a constitutional article gives it stronger protection.

## Section to place in AGENTS.md

Copy this section and fill in the repository’s actual commands during adoption.

```markdown
## Constitutional software engineering

Read the root CONSTITUTION.md before planning a change. Every revision
admitted to main must verify under its own constitution. Evaluate each
article in its stated context. At publication, check release claims
against the actual artifact being published. Hold the merge or
publication if its required verdict is unknown.

Check history before declaring first adoption. A previously ratified
constitution retains its amendment procedure for deletion, replacement
or restoration.

On first adoption, establish a human-ratified constitution, an amendment
command, a verification command, local Git hooks and an independently
protected admission check. Demonstrate authorized and unauthorized
amendments and a check that catches a deliberate violation. In an empty
repo this completes adoption. In an existing repo also audit the product,
processes and usage expectations. Propose one article per branch with
its verifier, observed baseline and reproducible mutation.

As PR author, list the relevant article IDs in the PR description and
explain their relevance. For each, give the exact edit that creates a
violation, the command to run, the expected rejection, and a link to
the evidence. Explain an empty list. Changes to checkers, configuration,
inputs, discovery or event detection make every affected article relevant.

As merging agent, independently check the author's list against the
final candidate, verify every article, and reproduce each relevant
mutation in a disposable copy. Confirm the named article rejects the
mutation for the stated reason. Also exercise a permitted case the
verifier could wrongly reject. For a population-wide claim, challenge
how the verifier discovers the required members. Link results to the
PR and rerun against a changed candidate.

Only a human may ratify constitutional text. Show what an amendment
would allow in this candidate. The protected gate must verify approval
of the exact old and new text under the previously trusted authority.
Verifier changes follow ordinary review unless an article says otherwise.
Escalate ambiguous wording with a concrete case. The public guide at
https://apiad.net/constitution.md is advisory. Record the version used
at adoption; later guide revisions cannot change local obligations.
```

The public guide can evolve. The text ratified in each repository remains the authority for that repository.
