- Feature Name: N/A
- Start Date: YYYY-MM-DD
- RFC PR: [rust-lang/rfcs#0000](https://github.com/rust-lang/rfcs/pull/0000)
- Rust Issue: [rust-lang/rust#0000](https://github.com/rust-lang/rust/issues/0000)

## Summary
[summary]: #summary

Modernize the crate maintainers team and standardize what it means to be an "official Rust crate."

## Motivation
[motivation]: #motivation

### Status quo
[status-quo]: #status-quo

Right now, the crate maintainers team exists to account for the small handful of crates that are officially under the rust-lang GitHub org. These crates are:

* [`cc-rs`]
* [`cmake-rs`]
* [`compiler-builtins`]
* [`ferris-says`]
* [`flate2-rs`]
* [`getopts`]
* [`glob`]
* [`hashbrown`]
* [`libc`]
* [`libz-sys`]
* [`log`]
* [`pkg-config-rs`]
* [`regex`]
* [`socket2`]

[`cc-rs`]: https://github.com/rust-lang/cc-rs
[`cmake-rs`]: https://github.com/rust-lang/cmake-rs
[`compiler-builtins`]: https://github.com/rust-lang/compiler-builtins
[`ferris-says`]: https://github.com/rust-lang/ferris-says
[`flate2-rs`]: https://github.com/rust-lang/flate2-rs
[`getopts`]: https://github.com/rust-lang/getopts
[`glob`]: https://github.com/rust-lang/glob
[`hashbrown`]: https://github.com/rust-lang/hashbrown
[`libc`]: https://github.com/rust-lang/libc
[`libz-sys`]: https://github.com/rust-lang/libz-sys
[`log`]: https://github.com/rust-lang/log
[`pkg-config-rs`]: https://github.com/rust-lang/pkg-config-rs
[`regex`]: https://github.com/rust-lang/regex
[`socket2`]: https://github.com/rust-lang/socket2

Currently, the team operates on a level of mutual trust where maybe one or two people actually maintain any given crate, but everyone on the team has access to merge changes for these crates and publish new releases if CI supports this. But, this already runs into a few issues:

* `hashbrown` is currently co-owned by the library team proper, who until recently did not share ownership with crate maintainers
* `regex` is categorized under its own subteam separate from crate maintainers
* Oh! Right…

It also turns out that the rust-lang org has *a lot* of official crates outside the purview of this team, published on crates.io. I'm going to shorten the list *a little* to only include things that have dedicated repositories, which aren't prefixed by names of projects like `rustc_` or `cargo_`:

* [`annotate-snippets-rs`] (cargo, compiler, wg-diagnostics)
* [`ar_archive_writer`] (compiler)
* [`cargo-bisect-rustc`] (compiler)
* [`chalk`] (types)
* [`datafrog`] (compiler, wg-polonius)
* [`dlmalloc-rs`] (compiler, libs)
* [`ena`] (compiler)
* [`futures-rs`] (wg-async)
* [`gccjit.rs`] (wg-gcc-backend)
* [`git2-rs`] (cargo)
* [`impl-trait-utils`] (wg-async)
* [`jobserver-rs`] (cargo, compiler)
* [`literal-escaper`] (compiler)
* [`measureme`] (compiler)
* [`polonius`] (wg-polonius)
* [`rust-bindgen`] (wg-bindgen)
* [`rustwide`] (docs.rs, infra)
* [`ssh2-rs`] (cargo)
* [`stacker`] (compiler)
* [`thorin`] (compiler)

[`annotate-snippets-rs`]: https://github.com/rust-lang/annotate-snippets-rs
[`ar_archive_writer`]: https://github.com/rust-lang/ar_archive_writer
[`cargo-bisect-rustc`]: https://github.com/rust-lang/cargo-bisect-rustc
[`chalk`]: https://github.com/rust-lang/chalk
[`datafrog`]: https://github.com/rust-lang/datafrog
[`dlmalloc-rs`]: https://github.com/rust-lang/dlmalloc-rs
[`ena`]: https://github.com/rust-lang/ena
[`futures-rs`]: https://github.com/rust-lang/futures-rs
[`gccjit.rs`]: https://github.com/rust-lang/gccjit.rs
[`git2-rs`]: https://github.com/rust-lang/git2-rs
[`impl-trait-utils`]: https://github.com/rust-lang/impl-trait-utils
[`jobserver-rs`]: https://github.com/rust-lang/jobserver-rs
[`literal-escaper`]: https://github.com/rust-lang/literal-escaper
[`measureme`]: https://github.com/rust-lang/measureme
[`polonius`]: https://github.com/rust-lang/polonius
[`rust-bindgen`]: https://github.com/rust-lang/rust-bindgen
[`rustwide`]: https://github.com/rust-lang/rustwide
[`ssh2-rs`]: https://github.com/rust-lang/ssh2-rs
[`stacker`]: https://github.com/rust-lang/stacker
[`thorin`]: https://github.com/rust-lang/thorin

And note that there are plenty of other crates which are published separately from the usual release process, but stored in various repositories for various teams.

And to be clear, *this probably isn't the full list*. Right now, it's extremely difficult to tell:

1. Who should be responding to issues and PRs for any given crate
2. Who should be handling publishing/yanking versions for any given crate
3. Which teams "own" various crates
4. What the "chain of command" is for various crates (if one maintainer is unresponsive, who do I ask next?)
5. Which crates are even maintained any more

And to be clear, these aren't all problems to be solved by this RFC, but this RFC plans to address at least one of these problems: the crate maintainers subteam is *not* a scalable solution for dealing with the overwhelming number of crates under the rust-lang org with various levels of maintenance.

### Unsolved problems
[unsolved-problems]: #unsolved-problems

Right now, there are several unanswered questions that this RFC hopes to answer. In particular, the fact that all these crates are owned by different teams is more of a liability than a benefit. While the teams maintaining crates should own the maintenance of their code, there should be an org-wide standardization of the subtler details of crate maintenance:

1. How should CI be set up?
2. Who should have the rights to publish crates?
3. Who is in charge of reviewing crates?
4. Which crates are included as part of Rust's standard release process, and which ones are released independently?

And again, note that this list of issues is `#[non_exhaustive]`. There is a lot to be gained by adding extra structure to what crate maintenance means in Rust: effectively, we can standardize things such that:

1. Onboarding new contributors to crates is easy, since they all operate largely in the same way
2. Teams can add new crates in separate repos without having to re-decide every part of that process
3. Infra can propose large changes to crate publishing and CI without having to consult every project team
4. `#![non_exhaustive]`

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

> [!NOTE]
> Since the guide-level/reference-level split is a bit weird for this RFC, the guide-level explanation describes the *endgame state* of the crate maintainers subteam, while the reference-level explanation will go into some of the specifics of how we get there.

### Scope

The crate maintainers team is scoped to all crates owned by the `rust-lang` org where the below *does not* apply:

* The crate is never published
    * Such crates should be marked `package.publish = false` explicitly for clarity
* The crate is handled as part of the Rust release process
    * Examples: `cargo`, `rustc`, `rustdoc`, `clippy`, etc.
* The crate is owned by a dedicated team or subteam who develops the crate
    * Examples: `rustup`, `mdbook`, `crates.io`, etc.
    * In general, all binary crates should be considered for becoming a dedicated devtools subteam, rather than being owned by crate maintainers

Again, reminder that this is the desired *endgame state*, not the expected state after this RFC is filed. There will be several crates in scope that aren't managed by the crate maintainers team even if this RFC is accepted, and migration will have to be gradual.

### Subteams

The crate maintainers team will remain a subteam of the library team, however, it will additionally be split into four parts:

* Crate maintainers
* Crate owners
* Trusted crate maintainers
* Trusted crate owners

Note that for actual logistical reasons, the "trusted" status may be simply an additional role under the relevant teams, however, it's simpler for the RFC to explain them as four distinct subteams.

In addition to being a proper subteam of the library team, it will also be a subteam of the infrastructure team. This means that even though it will be listed on the [governance page for the library team](https://rust-lang.org/governance/teams/library/), the high-level operation of and policy decisions for the crate maintainers team should involve both the library team and the infrastructure team, with each parent team providing input on different aspects of the process.

#### Crate owners

> [!NOTE]
> For the sake of simplicity, "crate" is used throughout the RFC to refer to repositories even if they contain multiple crates. Logistically, such repositories should also be set up so that the entire repository is one cargo workspace.

Crate owners are the users entrusted with publish and yank permissions for crates. Ownership is granular to the repository level, meaning that in general, users will be given publish permissions to all crates in a repository.

In general, every crate owned by the team must have at least one crate owner, although for "low-risk" crates like `ferris-says` the option is available to instead treat everyone on the crate owners subteam as their owner, regardless of whether said owners are explicitly trusted owners.

#### Trusted crate owners

Trusted crate owners are the subset of crate owners capable of making decisions about the crate maintainers team via the FCP process. At least three and at most eight members of the crate maintainers subteam should be delegated as trusted crate owners and this subset should be shuffled regularly. Said shuffling will be described later in the RFC.

They are also given blanket permissions to publish and yank all crates owned by the team as a backup in case of emergencies.

#### Crate maintainers

Crate maintainers are given permission to maintain crates owned by the crate maintainers team. This does not change from the existing crate maintainers team, with the exception of publish permissions.

Certain repositories may be limited to a strict subset of the crate maintainers for various reasons, and maintainers may be given separate permissions to maintain these repositories. In general, maintainership is scoped to the repository level, just like ownership.

#### Trusted crate maintainers

Trusted crate maintainers are members of the crate maintainers team with permission to maintain *all* crates on the crate maintainers subteam, disregarding individual repositories' preferences. These members are aware of the unique circumstances of every crate owned by the team *or* are trusted to ask in the cases they aren't aware of.

Trusted crate owners are all trusted crate maintainers, but you don't need to be a trusted crate maintainer to be a crate owner.

### Crates

Crates owned by the crate maintainers subteam are split into three permission levels. These levels *do not* indicate anything about the crates other than their permission structure within the crate maintainers team, with a smaller number indicating a smaller subset of users able to work on them.

* L3 crates can be maintained by anyone on the crate maintainers team and are owned by the entire crate owners team.
    * Examples: `ferris-says`
* L2 crates can be maintained by anyone on the crate maintainers team and have specific crate owners.
    * Examples: `log`
* L1 crates have specific crate maintainers and specific crate owners.
    * Examples: `compiler-builtins`, `libc`, `regex`

Note that in all cases, trusted maintainers and owners are able to act as maintainers and owners for any crate on the team, including L1 crates. In general, if there's uncertainty of what level a crate should be, it should be L1. Levels can always be changed if needed, and this process will be described later in the RFC.

### Team ownership

Some crates are effectively maintained by entire teams and do not make sense to limit maintenance solely to the crate maintainers subteam. For these crates, the limits on publishing and yanking versions still apply, but additional teams may be added on the repositories as *implicit maintainers*.

Whenever this occurs, the leads of the owning team are treated as *implicit owners* of the crates, allowing for the case where no owner is otherwise assigned to the crates via the crate owners subteam. Note that this is purely additive, and there may be additional owners on the crate owners subteam separate from these teams.

For the sake of the crate level system, *implicit maintainers* and *implicit owners* are not considered actual crate maintainers and crate owners, which means that there is still value in members of teams which own crates to join the crate maintainers or crate owners teams anyway. Additionally, per the usual rules for team leads, if a team owns a crate but does not have any leads, the leads of the closest parent team are chosen for implicit owners instead.

#### Explicit delegation

In addition to implicit maintainers and owners, teams may choose to explicitly delegate crate ownership and maintenance to subteams. For example, a team might wish to delegate ownership of its crates to its subset of members who can participate in FCP decisions, or it might wish to have dedicated subteams for maintainers of all their owned crates without being part of the parent team.

Such decisions do not require any input from the trusted crate owners, and can be done without their approval. Effectively, while the *default* assumption is that everyone on a team is an implicit maintainer and the leads are implicit owners, teams are free to change this default as they desire.

### Crate governance

In general, crates are broadly under the governance of their owners, with the exception of any decisions made by the trusted crate owners. This means that subjects like the below are all at the discretion of a crate's specific owners:

* What API the crate should have
* Minimum Stable Rust Version (MSRV) for the crate
* What constitutes acceptable breakage for the crate
* When new versions are published
* When versions are yanked

For team-owned crates, the governance of those crates is said to be determined by the team's governance, not simply the governance of its owners. (For example, a crate owned by the compiler team would have major decisions made via compiler team MCP or FCP. Otherwise, the team leads, being the implicit owners of the crate, would be the ones to decide instead.)

#### Default process

If a crate's owners *do not* choose to adopt their own governance model, they can adopt a governance model based upon the library team's ACP process. This means that reviewers (maintainers) can choose to accept new API changes at their own discretion, but contributors are encouraged to file issues with API proposals for larger changes.

By default, crate owners are not expected to perform an FCP for new releases, but are encouraged to solicit feedback for API changes from the ecosystem before publishing.

Note that this default mostly exists to "streamline" the process of creating new crates, and is purely elective.

### Team-wide governance

While crates do have a lot of discretion to govern themselves, there are several aspects of governance which are explicitly managed by the crate maintainers team, decided upon by FCP of the trusted crate owners subteam.

#### Membership

Since crate maintainers and owners are members of the Rust organization itself, there should be a minimum vetting process for new members being added as crate owners or maintainers. The process is designed to match the library team's process, and in general, library team FCPs altering this process also affect the crate maintainer teams.

Instead of `#t-libs/private`, there should be `#t-crate-maintainers/private` and `#t-crate-owners/private` channels for private discussions among maintainers and owners, respectively, which will exclude implicit maintainers and owners. Any explicit maintainer or owner can nominate a person to be a new maintainer or owner, with the additional requirement that non-trusted maintainers and owners can only nominate maintainers or owners for their own crates.

Changes to the trusted owners follow the library team's FCP selection process, where the trusted owners must be selected from the pool of trusted maintainers. Existing maintainers can be promoted to trusted maintainers with informal consensus by the trusted owners.

#### Inactivity policy

Crate maintainers are subject to an inactivity policy similar to the triage team: after a period of three months of inactivity, a trusted maintainer or crate owner for the crate in question can mark maintainers as alumni, revoking their permissions. Similar to the library team policy, such inactive members are allowed to self-nominate themselves to be reinstated if they wish to return later.

Owners have an increased inactivity period, where owners must be inactive for six months before removal. If the sole owner for a crate is inactive, a full year of inactivity is required, and the trusted owners must choose to instate a new owner or archive the crate.

Trusted maintainer removal follows the same inactivity policy for the library team. Trusted owners do not have an inactivity policy due to the team being redecided every year.

#### Crate nominations

New crates can be nominated very similarly to new members, although such nominations must be approved by trusted maintainers and can only be blocked by trusted maintainers. Crates must be nominated by someone who wishes to become an owner for that crate, although exceptions can be made for team-owned crates, where teams can decide who on the team is allowed to nominate team-owned crates and who is allowed to approve crates for team ownership.

As part of a nomination, additional owners and maintainers can be suggested for a crate, with such details needing to be determined *before* any ten-day timer starts. (If these details are changed, the timer resets and a new approval is required to restart it.)

Transferring an external repository into project ownership follows the same policy as crate additions, with a notable exception: the moderation team and leadership council must be consulted for all external transfers and given the opportunity to refuse the transferring of certain crates into the org. In particular, careful consideration should be taken to ensure that transferred crates have a license that makes them compatible for use within the Rust project.

External transfers must explicitly include a list of owners and maintainers to nominate, like any other crate, and cannot implicitly assume that all contributors for an external crate will become maintainers of the project-owned crate.

Like regular maintainer and owner nominations, moderation should be consulted for all new maintainers which are not currently project members. In general, care should be taken to consult moderation *before* recommending new maintainers to add to new crates, to avoid false hopes and awkward discussions.

#### Target support

Crates should all follow Rust's target tier policy, meaning that all crates should work on all tier-1 targets. An exception is made for non-portable crates, which only provide functionality for certain targets, although such crates should be explicitly marked.

Crates similarly are expected to not run automated testing for any targets below tier 2, since the project does not guarantee that things work on these targets, even though code may attempt to support them. If crates want to change this behavior, they should file an MCP with the compiler team to promote these targets to tier 2.

Support for "custom" targets should not be present in any crate; if a crate wishes to support a new target, it should file an MCP with the compiler team to add a new tier-3 target.

Crates are allowed to "bump up" tier-2 targets to tier-1 in their own testing, i.e., some crates may choose to block changes on target support that is otherwise not required for the compiler or standard library. A good example of this is libc, which is tested on most tier-2 targets.

#### Unstable support

Crates are allowed to *optionally* use features which only work on nightly or beta versions of the compiler, but should still build on at least the latest stable Rust version in general. If a crate wishes to exclusively depend on unstable features, that crate must get explicit approval from the teams that own those features: for example, if a crate wished to depend on an unstable type system feature, they would need approval from the types team.

This policy mostly exists to avoid undue pressure being put on unstable feature work, to avoid issues such as:

* "Well, if you removed this feature, we'd have to archive our crate"
* "So many people use our crate, so, you should prioritize this feature"
* `#![non_exhaustive]`

#### Crate archival

Any crate's owners may decide to archive a crate if they wish to end support for it. Such process should be done via combined FCP of the owners and the owning team (if relevant), to allow time for people to raise concerns about archival. Maintainers of crates are allowed to raise blocking concerns for archival FCPs.

The trusted crate owners are allowed to veto archivals *or* concerns blocking archivals with their own FCPs. If the trusted crate owners decide to veto an archival, after FCP completes, the crate is then transitioned into maintainership by the crate maintainers team, adopting the default governance process. When this occurs, former maintainers (including implicit maintainers) are given the option to be added as explicit maintainers of the crate via the crate maintainers team.

An exception for crate archival is made if the crate depends on an unstable feature and that feature is removed. In these cases, the crate is automatically ready to be archived and no FCP is necessary.

For the sake of policy, transferring crate ownership outside of the rust-lang organization is considered equivalent to archival, with a notable exception: the moderation team and leadership council must be consulted for all external transfers and given the opportunity to refuse transferring ownership to particular individuals or organizations. If no suitable owner can be decided for the crate, it must be archived instead.

#### Ownership transfer

Teams owning crates may volunteer to transfer ownership to the crate maintainers team, requiring a process similar to the crate archival procedure: the owning team proposes an FCP to transfer ownership, and after the FCP ends, ownership is transferred and existing maintainers are invited to continue maintaining the crate.

Similarly, crates can transfer ownership to other teams instead (both from a third team's ownership or from crate maintainers ownership), although existing maintainers are only invited to become maintainers of the transferred crate, not members of the other team. If maintainers would like to join that team, they have to ask that team directly instead.

#### Last-resort mechanisms

Similarly to the library team, crates also have last-resort mechanisms in case maintainers are unhappy with a crate's current ownership. The policy is expected to match the library team's policy, with any trusted maintainer being able to start a vote of no-confidence for a particular crate's owners or the trusted owners team. Votes against a crate's owners must be done by that crate's maintainers (including trusted maintainers), and similarly, votes against trusted crate owners must be done by the trusted crate maintainers.

All resulting tallying should be done according to the library team policy, after which new owners are to be either appointed by the trusted owners, or by the trusted maintainers if the trusted owners are the ones being removed.

Note that trusted maintainers have to be the ones to invoke these mechanisms.

##### Team-owned crates

These last-resort mechanisms are not available for crates which are owned by teams, since team-level disputes are under the purview of moderation and the leadership council. In general, if the crate maintainers team feels that a crate should be transferred out of team ownership into ownership by the crate maintainers team, there is no system in place that allows them to force that team's hand; they just have to have the discussion the hard way.

Trusted owners are always allowed to propose FCP for transferring ownership, being co-owners of crates, but team members are also allowed to block those FCPs, being maintainers. So, ultimately, there is no way to sidestep having a conversation, and the crate maintainers team cannot usurp crates from other teams' ownership.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

This section goes into the specific details of the adoption of this RFC, and how to transition to the state presented in the RFC. A lot of these details are fuzzy intentionally because they are to be determined by the new team as new crates are onboarded, and there isn't a one-size-fits-all solution.

### Team infrastructure

Right now, the `team` repository manages all the permissions across the Rust project and would likely need changes to support a large crate maintainers team.

In particular, individual teams can support dedicated "roles" to indicate statuses within those teams, rather than simply becoming new subteams, and this feels ideal for crate maintenance since having dedicated roles for crates instead of dedicated subteams helps avoid inflating the list of teams on the website.

The problem is that right now, these roles are purely decorative (expect the special team lead role) and a requirement for adopting this RFC would be to be able to explicitly separate out team members with particular roles into dedicated GitHub subteams, or at least add these people as contributors to repositories without needing to name them individually.

So far, some work has already been done to ensure that the crate maintainers team *has* these roles for its existing crates, and they are now displayed properly on the website, but additional work would nede to be done to actually make these permissions a reality.

Additionally, the ability to publish and yank crates via Zulip would need to be scoped to specific crate owners as well.

### Repository setups

Currently, each maintained crate has bespoke CI setups. This is a bit of a problem because it makes updating or augmenting these setups tricky and convoluted. They all have different ways triagebot is set up (if at all), may or may not use a merge queue, and may or not have branch protection set up in various ways.

Part of adopting this RFC should involve an attempt to standardize repositories so that people have a better idea of what they're getting into, so that the number of exceptions is small. Crates like `libc` and `compiler-builtins` will still have their own weird setups, but ideally, most of the maintained crates can be set up in similar ways.

Ideally, the end result would be a common template that could be used for creating new crate repositories, with examples of the various knobs that can be turned depending on various use cases (workspaces containing multiple crates, testing weird targets, etc).

Additionally, each repository should have a consistent merge queue setup that ensures that things like josh subtrees can't be easily messed up by normal maintenance.

Making guarantees like MSRV automatically verified by CI goes a long way to ensuring that new maintainers don't need to read up on lots of special details to help support a crate.

### Inventories of existing crates

As demonstrated in the motivation, there are lots of crates owned by a variety of teams that may or may not actually be maintained by those teams. Part of onboarding will involve taking an inventory of these crates and asking teams questions such as: do you actually want to maintain this as a team, or would you rather it be part of the crate maintainers team instead?

In general, each team would have to officially vote to adopt this RFC for its crates *before* the governance of the crate maintainers team actually applies. The adoption of this RFC only indicates that the library team and the existing crate-maintainers crates are to adopt this new governance.

## Drawbacks
[drawbacks]: #drawbacks

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

## Prior art
[prior-art]: #prior-art

## Unresolved questions
[unresolved-questions]: #unresolved-questions

## Future possibilities
[future-possibilities]: #future-possibilities

### Library experimentation

One particularly compelling case for official crates is experimenting with APIs that people *want* in the standard library, but don't really fit in the standard library for one reason or another.

For example, right now, `hashbrown` as an official crate is particularly helpful because it allows experimenting with APIs for hash tables without actually modifying the standard library `HashMap` and `HashSet`, even though they are internally used for those types. New APIs can be added and used by stable crates without worrying about breaking existing APIs, and once enough people demonstrate their use, they can be added to the standard library.

A lot of feedback given to the library team is "I'll wait until it's on stable," which is not particularly helpful feedback, since we can't really change stable APIs. Being able to offer these APIs via official crates instead allows people to experiment with them on stable Rust before they're offered officially. Not all APIs can do this, but for the ones that can, it's invaluable.

### Exposing useful compiler/devtools code

Right now, a lot of code in the compiler and the project's various tools *is useful* outside of the context of a Rust compiler or tool, but isn't available for use because it's deeply embedded in the compiler and/or these tools. It would be really nice if some things, like arenas, data structures, etc. could be maintained as external crates so that others could leverage tools that are used by the compiler.

These implementations still can be changed whenever; breaking changes are allowed, after all! But at least, in the meantime, people can still leverage the code that's being used and it can have a standard strategy for being published without having to extract bits from the compiler itself.

### Sporadically maintained code

A lot of very useful ecosystem crates are actually ideal candidates for being maintained by the project because they generally don't receive many contributions, but when they do, they'd like to receive them quickly.

For example, a lot of the various Unicode crates are only updated once a year when a new Unicode version comes out, when a new change to the language improves the code, or when someone thinks of a new way to refactor the API. These kinds of patterns are very easily supported by a large base of maintainers, where chances are that at least one person will be available to look at them when they show up, but are very difficult to support as an individual, since you don't need to devote time to it until you suddenly do, where you might not be able to find that time.

### Maintaining our dependencies

A lot of crates are actually depended on by the Rust compiler and tools, but some of them are maintained by individuals outside the project without project support. This helps provide a path for important dependencies to be actually supported by the project, rather than just used by it. Note that this is not meant to replace other initiatives like the [Rust Innovation Lab](https://rustfoundation.org/rust-innovation-lab/) (run by the Rust Foundation), but complement it.
