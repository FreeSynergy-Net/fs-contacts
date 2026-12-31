# Open work – fs-contacts

These are the open items for this repo, moved here from the central checklist on 10.12.2026.

- [ ] 21.12. AI settings in contacts frontend · Contacts frontend has no AI settings form or create command yet; the mark channel for tiles is missing in components
- [ ] 21.12. Avatar linked to the profile · The built figure is a model on the person profile and renders the profile picture, and the reverse
- [ ] 21.12. Contact-app reference dossier and pictures for people · Reference for people and groups is a contact app: its menus, views and states still need a dossier in the same pattern as the first dossier, a picture list, and a theme; the contact group maps to the distribution-list frontend; file list and licence header check per file are open.
- [ ] 21.12. No tag until the data-only replacement works and has a real review; the old code stays until then · open
- [ ] 21.12. Contacts form-by-kind section · The contacts fill file needs a [form-by-kind] section for person.update naming the AI settings form
- [ ] 21.12. People list AI-kind column needs components 0.7.2 · the AI kind column needs components 0.7.2 pinned
- [ ] 21.12. People list rows carry no kind field · the human or AI marker is stored on the Person object, and the rows form has no kind; a form-by-kind frontend cannot read it today; a real wire row could not be quoted (decision needed)
- [ ] 21.12. People module contacts workbench shows the mark not drawn · the contacts view does not show the sensitive mark and the AI account is not marked on cards
- [ ] 21.12. Profile kind filter in the contacts program · per-person view setting that hides profile kinds and sources, with facet counts and search that ignores the filter; hide is never delete and never a right
- [ ] 21.12. Stale window does not refresh after another window saved, and the dialog shows the raw code form-source-conflict · window A keeps the old list and the raw code is shown to the person instead of a text

- [ ] 28.12. The cards view (`people-cards`, tile-grid) of the old shape was removed with the old fill; add it as a second frontend of the same module when views switch (a view of the same records, not a frontend of its own).
- [ ] 28.12. The cards of 21.12. were sorted once in this head: lines about the removed code, old branches and the 0.0.15 release are deleted; the module cards and two installer cards moved to the cards of the people module and of the installer; the cards left here are the program's own (AI settings form, avatar, dossier, no tag until the replacement works and is reviewed, AI kind column, kind filter, mark drawn, stale window).

- [ ] 31.12. The contract id in `scaffold.toml` was drawn by hand: the tool replaces it. The window shows the chosen person with the block `detail-page`; a person-specific block (kind, avatar, AI settings) is a card for the forms catalog. The AI commands of the module (person.ai.*), the kind change (actor.kind.change) and the search are not in the menu yet.
- [ ] 01.01. `program.toml` (format fsp/1) is the installed description of the program: the older generated files (`scaffold.toml`, `packaging/layout/fs-contacts-layout.toml`, the generated metainfo and desktop entry, the generated workflows) go when the successor of the generator packs the program file; until then they stay and nothing regenerates them. The people-to-contacts card titles in this list still say People: rename on the next touch.
- [ ] 01.01. When the readers of the successor files exist, `scaffold.toml` and `packaging/layout/` go: `program.toml` (fsp) and the frontend file (fsf, which names its engine in its header; `forms/contacts-list.toml` still says `exec = "fs-forms-run"`, the retired runner) travel inside the package as the sources.
