# fs-contacts – Design

Pattern: Description (a program that is only data: manifest, forms, texts) over one module. Replaces the earlier long design (core, server, directory, window; archive branch `archiv/2026-11-27/pre-data-only`, commit `b3e6381b5f7a77ae1cf892bcccced85e5b47e7c7`) and the data package of the old blueprint (`scaffold.toml`, module `person`, type `Profile`).

1. fs-contacts is a program with zero own code (CLAUDE.md section 4): `program.toml` (format fsp/1: the program, the module it needs, its frontends), the forms description `forms/contacts-list.toml` (Format 4, import form), the texts `texts/*.mf2`, icon names and the desktop entry. It declares no types and no commands of its own.
2. The module `person` (released 0.9.1, contract person 0.0.5, kinds `Person` and `Profile`; repo `fs-module-person`, sheet on the core object host) owns the person records, the rules and the commands. The program only says how to show them and which commands the menu names.
3. One human is one person record (the account the door stamps); a written-down contact is a record that describes no actor. The first person is made by the module's own step `me.create` (human only), not by this program.
4. The form words rows@1.1.0 and single-record@1.3.0 and the commands (me.create, person.profile.create, person.update, person.delete) are those of the generated `catalog/commands.json` and `catalog/forms.json` of the tag 0.9.1.
5. Samples are the module's (`samples.toml`), one source; this program carries none.
6. Release: the package carries `program.toml` as a plain file with the package's name and version; the package installs `fs-contacts` as a link to the starter (argv0).
