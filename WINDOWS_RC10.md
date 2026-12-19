# Windows 0.109 development

The owner selected [Linux 0.109.1 RC10](https://github.com/Shelin-boop/Quillbinder_Collection/releases/tag/v0.109.1-rc10), commit `3db4394f1d17fc91aebef319b328b80e3aa38207`. The published RELEASE_HANDOVER.md has SHA-256 `1ac02faa648220a6807591af79567cd511711852ccc0c198804eec1f81ca67f0`. Windows starts its independent patch line at 0.109.0 dev. Compatibility is pending.

The Windows import at 18216578 predates parts of the published RC9. Compare from that import, including ToolHost 1.6 and the search selection and Live Sync detach fixes. Keep native Windows security, media, backup, dictionary and update implementations. The upstream platform split removed Windows files, so never use upstream deletions as a removal list.

## Evidence required

- [ ] Native build and installed dictionary checks. Run v0108a, v0109a, m8, fixes and v0106b for hit navigation, search refresh and the reported crash. Repeat after edits, saves and reopening a project.
- [ ] Install the packaged Story Arc DLL in storyarc. Check both analysis methods, exports, zoom and keyboard operation on a long draft. Check v0100c and v0990n with volume changes during speech, then test on real audio hardware.
- [ ] Run v0108b for import cancellation, binder history, settings search, backup identity, personal file export and first start. Verify encrypted names and recovery, mind map round trips, signature expiry and revocation, release switches and Live Sync disconnects.
- [ ] Reconcile the remaining inventory in FUNCTIONAL_ACCEPTANCE.md, including English and German help, UI and accessibility. Run both directions of Linux interoperability with project copies, encryption and Live Sync.
- [ ] Test one full Windows 11 installer, clean install, upgrade, full-file update, rollback, recovery and uninstall. Record hashes, logs, open issues, owner privacy review and human acceptance per QUALITY_AND_TESTING.md before release.
