# Test shoot: KDE contacts program (KAddressBook) as the reference of the contacts frontend

What this is: the user photographs KAddressBook (all menus, views, dialogs, states); the pictures then fill the three parts below. Until they come, each part says what we already know and what the pictures must answer. The program stays zero own code (CLAUDE.md section 4): everything below is descriptions, objects and cards for the owners named in each part. The pictures stay local, never in a repository (foreign images). The shoot is a reference for ideas, UX and UI only; nothing of KAddressBook is copied.

## Part 1. FRONTEND (list, one contact, modes, toolbar, search, groups, context menu)

Known: `forms/contacts-list.toml` has source 1 (list of Profile, form rows@1.1.0) and source 2 (the chosen one, form single-record@1.3.0), the menu `menu-contacts` (me.create, person.profile.create with ctrl+n, person.update, person.delete) and the standard program menu. Read mode before edit mode is the rule of the modes (the window shows the record read-only; change opens the edit path, the flows `new-contact` and `change-field`).

The pictures must answer (one picture list row each):
1. List: columns or one-line rows, avatar or initial in front, sorting (name, last, organisation), a separator letter bar or index, how many rows before a scroll; the empty state and the state "still loading".
2. Detail (read): order of the blocks (name and photo on top, then phones, mails, addresses, dates, notes), what is shown only when filled, the action buttons on a value (write a mail, call, show the address on a map).
3. Edit: which fields are in the first screen and which behind "add field"; repeating fields (several mails and phones) with a type label (home, work); save and cancel placement; the stale-window conflict text.
4. Toolbar and menu: the command names and their order, which are toolbar buttons, which only menu; keyboard keys.
5. Search: one field over all values, a filter by group, a quick filter; the no-result text.
6. Groups and tags: a side panel or a filter; create group, add to group by menu or by drag; distribution list view of a group.
7. Context menu: the rows on a list entry and on a value (copy, send, open, delete), which are disabled and how that is said.
8. Second view of the same records (cards grid): existing card of 28.12.; the view is not a frontend of its own.

Cards out of this part (owning repository in brackets, filled when the pictures show the need):
1. [ ] the forms words the compositor still lacks for: index letter bar, avatar-or-initial in a row, a typed repeating value row with a label (word for "field group with a kind label"), an action button on a value (fs-core-compositor).
2. [ ] the engine drawers for the above and for the toolbar with icon buttons and the side panel of groups (the fs-engine-* crates).
3. [ ] the command names the menu lacks today: search, group create, add to group, import, export (module people owns the words; the program only names them).

## Part 2. DATA (what a contact stores, as objects)

Known: one contact = one Profile object of the module people (a card, JSContact RFC 9553 model in `fs-lib-jscontact`, JSON only at import and export), `describes` links the Profile to the anchor Person ("me" or a contact that is a person of this installation), a written-down contact describes no actor, the envelope carries the sensitive mark. Value kind crates: `fs-object-email-address` and `fs-object-phone-number` (first heads, not on main yet), `fs-object-date` and `fs-object-date-time` (birthday, anniversary), `fs-object-place` and `fs-object-geo-point` (address position), `fs-object-language-tag`, `fs-object-media-type`, `fs-object-raster` (on main) with the PNG and later JPEG XL packages (photo, JPEG XL is the image standard), `fs-object-text` (notes). Import and export formats: `fs-format-jscontact` (its main holds the idea only) and `fs-format-vcard` (first head, waits for the index).

Fields to confirm or add from the pictures (each field = an object value, not a string; repeating values are owned parts with a kind label):
1. Names: given, family, additional, prefix, suffix, nickname, display name, phonetic name, file-as.
2. Several e-mails, phones, postal addresses (street, locality, region, code, country), messaging and web links, each with a kind label and a preferred mark.
3. Dates: birthday, anniversary; date without year allowed.
4. Photo (raster object), organisation, unit, job title, role.
5. Notes (text object), categories (free tags) and group membership, links to other contacts (relation: partner, manager, assistant), link to the group objects of the module groups, link to the me object.
6. Fields KAddressBook has that we do not: to read from the pictures (blog, profession, gender, spouse, custom fields, key/signature).

### Field table, first draft (from the vCard model KAddressBook works on, NOT yet from pictures: the pictures confirm or correct every row)

Column 1 = the field as a contact program of this kind shows it; column 2 = the JSContact (RFC 9553) property of the card model the people module stores; column 3 = the value kind (an object crate, or the note "card" = a value of the card model itself).

1. Name parts (prefix, given, additional, family, suffix) -> `name.components` (title, given, given2, surname, generation), `name.full`, `name.isOrdered` -> card.
2. Nickname -> `nicknames` -> `fs-object-text`.
3. E-mail addresses with a type (home, work) and a preferred mark -> `emails` (contexts, pref) -> `fs-object-email-address`.
4. Phone numbers with types (home, work, mobile, fax, pager, video) -> `phones` (features, contexts, pref) -> `fs-object-phone-number`.
5. Postal addresses with types (home, work, postal, parcel) -> `addresses` (components: number, street, locality, region, postcode, country; contexts; pref; `coordinates`) -> card, with `fs-object-place` for the coordinates.
6. Birthday, anniversary -> `anniversaries` (kind birth, death, wedding; a date without year allowed) -> `fs-object-date`.
7. Organisation, unit, job title, role -> `organizations` (name, sortAs, units) and `titles` (kind title, role) -> `fs-object-text`.
8. Photo, logo, sound -> `media` (kind photo, logo, sound; `mediaType`) -> `fs-object-raster` for the picture (JPEG XL is the image standard), `fs-object-media-type`.
9. Web address, blog, messenger (IM) address -> `links` and `onlineServices` (service, user) -> card.
10. Notes -> `notes` (note, created, author) -> `fs-object-text`.
11. Categories, tags -> `keywords` and `categories` -> `fs-object-text`.
12. Spouse, manager, assistant, relation to another contact -> `relatedTo` (relation keys) -> the link to the other Profile object (an object reference, never a copied name).
13. Preferred language, time zone -> `preferredLanguages` and `addresses[].timeZone` (the time zone belongs to an address; `localizations` holds localized values of other properties, not a time zone) -> `fs-object-language-tag`, `fs-object-time-zone`.
14. Public key, signature key -> `cryptoKeys` -> `fs-object-public-key` (first head, not on main yet).
15. Group and distribution list (a card of kind `group` with `members`) -> JSContact `kind = group` and `members` -> a link to the group objects of the module groups (no second list of members in the contact).
16. Unique id, revision, created, updated -> `uid`, `updated`, `created` -> the object envelope (id, revision, times), never typed by the person; a foreign UID of an import is kept only as a lookup hint and never merges a contact without the person's confirmation.
17. Free custom fields (KAddressBook allows them) -> vendor-prefixed extension properties of the card (RFC 9553 allows them) -> open question: a typed object per custom field or a text field; the pictures show how often they are used; until then a custom field is imported as a note line, never dropped silently. `personalInfo` is a different thing (hobbies, interests, expertise): it gets its own row when the pictures show such fields.

Rules for every row: the value is an object of its kind (not a string that is parsed later); a repeating value keeps its type label and preferred mark; a sensitive field follows the sensitive mark of the Profile (a contact is where a person is, ADR 0029); what the model cannot hold is refused at import with a named reason, never lost.

Cards out of this part: 
1. [ ] a field table mapping every KAddressBook field to a JSContact property and to a value kind (an object crate exists, or a card for a missing kind: relation, postal address as its own kind or as a structured text) (fs-module-people).
2. [ ] which of these fields the people module already holds (the kind tests of `fs-person-service` and the card model of `fs-person`); the missing ones become rows of a case table of the kinds, which does not exist on main yet and is created in the conversion wave 0.10.0 (fs-module-people).
3. [ ] the sample set: a richer sample set (today `crates/fs-person/src/sample_data.rs` of the people module; five people with several mails, phones, a birthday, a group) so that the test shoot of our window has the same kind of data as the KAddressBook pictures (fs-module-people, samples are the module's, none in the program).

## Part 3. SET-UP AND SETTINGS (program settings, first run, import)

Known: the program has an empty settings catalog (removed in the fsf wave; settings are per program and only for what this program needs), `me.create` makes the first person (human only), the module serves samples on first start.

The pictures must answer:
1. First run: what KAddressBook asks or shows first (empty state with "import" and "new contact"), the address book sources it sets up (local, KDE akonadi resources, CardDAV, LDAP).
2. Settings pages: display (name order, sort, date format, phone format), the default address book, the quick filter, the view toggles.
3. Import: vCard file, KDE import (akonadi vcard folder, its groups and photos), CSV; export: vCard, JSContact, CSV; the dialog for duplicates and merging.
4. Sync sources: CardDAV and LDAP are connections of the connection family, not program code.

Cards out of this part:
1. [ ] settings this program really needs (only those the pictures prove: name order, sort order, date format, default view): the people module or the program's settings description, decided per setting by the owner of the module settings (no global settings page).
2. [ ] first-run flow as a workflow description (me.create, then import or new contact) using the existing flows `new-contact` and `change-field` as the model.
3. [ ] import: vCard via `fs-format-vcard`/`fs-format-jscontact` (wait for the index), KDE folder import as a format package reading the akonadi vcard files, duplicate check never merges by a foreign UID without the person's confirmation (rule of the vcard card); CSV via `fs-format-csv`.
4. [ ] sync sources CardDAV and LDAP: connection packages of the connection family, named by the module (later).

## How the pictures are used
1. The user runs the photo session; the pictures stay local (never in a repository).
2. One helper reads them and fills the three picture lists above (numbers 1 to 8, the field table, the setting list).
3. The cards above are then split per owner with real content; this file is deleted when the cards are in the CHECKLISTs of their repositories.
