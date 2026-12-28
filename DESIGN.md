# fs-people – Design

Pattern: Description (a program that is only data: manifest, forms, texts) over one module. Replaces the earlier long design (core, server, directory, window; archive branch `archiv/2026-11-27/pre-data-only`, commit `b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`) and the data package of the old blueprint (`scaffold.toml`, module `person`, type `Profile`).

1. fs-people is a program with zero own code (CLAUDE.md section 4): `program.toml` (format `fs-program/1`: the program, the module it needs, its frontends), the forms description `forms/PE-F1-people.toml` (Format 4, import form), the texts `texts/*.mf2` and icon names. It declares no types and no commands of its own.
2. The module `people` (contract people 0.1.0, kind `person`, object `Person`; repo `fs-module-person` renaming to `fs-module-people`, sheet on the core object host) owns the person records, the rules and the commands. The program only says how to show them: a list and one person, read only for now.
3. One human is one person record (the account the door stamps); a written-down contact is a record that describes no actor. The first person is made by the module's own step `me.create` (human only), not by this program.
4. The form words and blocks are copied from fs-movies and are unverified against the module's generated catalog, which does not exist yet; create, change and delete are named only after it exists (CHECKLIST.md).
5. Samples are the module's (`samples.toml`), one source; this program carries none.
6. Release: none until the release path reads `program.toml` (CHECKLIST.md). The released 0.0.20 with the module `person` 0.9.1 is the old path.
