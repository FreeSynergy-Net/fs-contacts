# Open work – fs-people

These are the open items for this repo, moved here from the central checklist on 10.12.2026.

- [ ] 21.12. AI settings in people frontend · People frontend has no AI settings form or create command yet; the mark channel for tiles is missing in components
- [ ] 21.12. Avatar linked to the profile · The built figure is a model on the person profile and renders the profile picture, and the reverse
- [ ] 21.12. Contact-app reference dossier and pictures for people · Reference for people and groups is a contact app: its menus, views and states still need a dossier in the same pattern as the first dossier, a picture list, and a theme; the contact group maps to the distribution-list frontend; file list and licence header check per file are open.
- [ ] 21.12. No tag until the data-only replacement works and has a real review; the old code stays until then · open
- [ ] 21.12. People form-by-kind section · The people fill file needs a [form-by-kind] section for person.update naming the AI settings form
- [ ] 21.12. People list AI-kind column needs components 0.7.2 · the AI kind column needs components 0.7.2 pinned
- [ ] 21.12. People list rows carry no kind field · the human or AI marker is stored on the Person object, and the rows form has no kind; a form-by-kind frontend cannot read it today; a real wire row could not be quoted (decision needed)
- [ ] 21.12. People module contacts workbench shows the mark not drawn · the contacts view does not show the sensitive mark and the AI account is not marked on cards
- [ ] 21.12. Profile kind filter in the people program · per-person view setting that hides profile kinds and sources, with facet counts and search that ignores the filter; hide is never delete and never a right
- [ ] 21.12. Stale window does not refresh after another window saved, and the dialog shows the raw code form-source-conflict · window A keeps the old list and the raw code is shown to the person instead of a text

- [ ] 28.12. Create, change and delete: name the commands of the module `people` in the forms description once its generated `catalog/commands.json` exists (me.create is the first-person step, delete is the native `person.delete`, human only); until then the program is read only. Also the form words and blocks (rows@, single-record@, grid, detail, empty-state, partial-notice, workbench) are copied from fs-movies and UNVERIFIED against the module and the block catalog.
- [ ] 28.12. The cards view (`people-cards`, tile-grid) of the old shape was removed with the old fill; add it as a second frontend of the same module when views switch (a view of the same records, not a frontend of its own).
- [ ] 28.12. The release path still reads `packaging/` and the workflows of the old blueprint; `fs-blueprint check` does not know `program.toml`. Move the release to the program shape (manifest -> package) and delete `packaging/` then; no new 0.0.x tag of the old path meanwhile.
- [ ] 28.12. K1 (A2 row 12579, A4): `packaging/frontends/people-cards.metainfo.xml` and `people-manager.metainfo.xml` described removed frontends and were deleted; the frontend `people-list` has no metainfo yet (the release path reads program.toml later, see the card on the release path). `packaging/net.freesynergy.People.desktop` stays until then.
- [ ] 28.12. K2 (A2): the five texts exist twice, in `texts/*.mf2` and as `[[message]]` rows of the forms file: drop the rows when the host reads mf2 (owner: the host words, fs-forms-run).
- [ ] 28.12. K3 (A2) done in this head: the 21.12. cards were sorted once: lines about the removed code, old branches and the 0.0.15 release are deleted; the module cards and two installer cards moved verbatim to `.scratch/ideas/CARDS-from-fs-people-for-the-modules-2026-12-28.md`; the cards left here are the program's own (AI settings form, avatar, dossier, no tag until the replacement works and is reviewed, AI kind column, kind filter, mark drawn, stale window).
- [ ] 28.12. The program name: the card of 21.12. said fs-people becomes fs-contacts; today the program is `people` (S 28.12.: fs-people first). Confirm or restate the name before any tag.
- [ ] 28.12. Nothing is released from this repo until the release reads `program.toml`: `release.yml` still says "built from scaffold.toml" (scaffold.toml is gone), so a tag would fail or ship the old shape.
