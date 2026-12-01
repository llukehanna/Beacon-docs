# Beacon: file structure

Every tracked file in the private source repository, 656 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── e2e.yml
│       ├── extract.yml
│       ├── live-check.yml
│       └── reseed.yml
├── api/
│   ├── actions.ts
│   ├── api.test.ts
│   ├── functions.ts
│   ├── links.ts
│   ├── mcp.ts
│   ├── objects.ts
│   └── reset.ts
├── docs/
│   ├── decisions/
│   │   ├── 0001-osdk-shaped-data-seam.md
│   │   ├── 0002-claude-extraction-grounding-fixtures.md
│   │   ├── 0003-shared-rubric-module.md
│   │   ├── 0004-abstention-over-guessing.md
│   │   ├── 0005-deterministic-providers.md
│   │   ├── 0006-append-only-history-in-application-code.md
│   │   ├── 0007-human-approval-before-rules-apply.md
│   │   ├── 0008-workers-and-snapshot-reset.md
│   │   ├── 0009-hyperdrive-connection-pooling.md
│   │   ├── 0010-profile-fields-not-axes.md
│   │   ├── 0011-traits-and-rubric-as-data.md
│   │   └── README.md
│   ├── media/
│   │   ├── golden-path.gif
│   │   ├── golden-path.mp4
│   │   └── social-preview.png
│   ├── screenshots/
│   │   ├── desk.png
│   │   ├── home.png
│   │   ├── review.png
│   │   └── rules.png
│   ├── architecture.md
│   ├── deploy.md
│   ├── development-history.md
│   ├── error-analysis.md
│   ├── evals.json
│   ├── evals.md
│   ├── foundry-origins.md
│   ├── mcp.md
│   ├── ontology.md
│   ├── production-roadmap.md
│   └── security.md
├── e2e/
│   ├── about.spec.ts
│   ├── barriers.spec.ts
│   ├── clear-reset-cooldown.ts
│   ├── desk.spec.ts
│   ├── env.ts
│   ├── export.spec.ts
│   ├── global-setup.ts
│   ├── home.spec.ts
│   ├── lookalikes.spec.ts
│   ├── mcp.spec.ts
│   ├── pipeline.spec.ts
│   ├── polish.spec.ts
│   └── … and 9 more files
├── fixtures/
│   ├── clustering/
│   │   ├── .gitkeep
│   │   └── clusters.json
│   └── extraction/
│       ├── .gitkeep
│       └── claude-haiku-4-5.jsonl
├── public/
│   ├── _headers
│   ├── apple-touch-icon.png
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   ├── manifest.webmanifest
│   ├── og.png
│   └── robots.txt
├── scripts/
│   ├── brand-assets.ts
│   ├── check-sanitized.mjs
│   ├── cluster-fixture.ts
│   ├── eval.ts
│   ├── extract.ts
│   ├── fixture-files.ts
│   ├── gen-migrations.ts
│   ├── live-check.sh
│   ├── migrate.ts
│   ├── ontology-doc.ts
│   ├── record-demo.ts
│   └── seed.ts
├── server/
│   ├── actions/
│   │   ├── apply.ts
│   │   ├── common.ts
│   │   ├── drift.test.ts
│   │   ├── drift.ts
│   │   ├── findings.test.ts
│   │   ├── findings.ts
│   │   ├── firms.test.ts
│   │   ├── firms.ts
│   │   ├── params.test.ts
│   │   ├── params.ts
│   │   ├── registry.test.ts
│   │   ├── registry.ts
│   │   └── … and 7 more files
│   ├── clustering/
│   │   ├── choose.ts
│   │   ├── claude.ts
│   │   ├── clustering.test.ts
│   │   ├── fixture.ts
│   │   ├── heuristic.ts
│   │   └── types.ts
│   ├── db/
│   │   ├── migrations/
│   │   │   ├── 0001_baseline.sql
│   │   │   ├── 0002_text_timestamps.sql
│   │   │   ├── 0003_integrity.sql
│   │   │   ├── 0004_trait_catalog.sql
│   │   │   └── 0005_firm_trait_value.sql
│   │   ├── client.ts
│   │   ├── ddl.ts
│   │   ├── history.ts
│   │   ├── integrity.test.ts
│   │   ├── legacySchema.fixture.ts
│   │   ├── meta.ts
│   │   ├── migrate.test.ts
│   │   ├── migrate.ts
│   │   ├── migrations.generated.ts
│   │   ├── ordering.test.ts
│   │   ├── ordering.ts
│   │   ├── repo.test.ts
│   │   └── … and 3 more files
│   ├── dev/
│   │   └── vitePlugin.ts
│   ├── enrichment/
│   │   ├── enrichment.test.ts
│   │   ├── providers.ts
│   │   ├── random.ts
│   │   └── reconcile.ts
│   ├── eval/
│   │   ├── failures.test.ts
│   │   ├── failures.ts
│   │   ├── metrics.test.ts
│   │   ├── metrics.ts
│   │   ├── pipeline.test.ts
│   │   ├── pipeline.ts
│   │   ├── report.test.ts
│   │   ├── report.ts
│   │   ├── rules.test.ts
│   │   └── rules.ts
│   ├── extraction/
│   │   ├── budget.test.ts
│   │   ├── budget.ts
│   │   ├── committed-fixtures.test.ts
│   │   ├── contract.ts
│   │   ├── documents.test.ts
│   │   ├── documents.ts
│   │   ├── fixtures.test.ts
│   │   ├── fixtures.ts
│   │   ├── grounding.test.ts
│   │   ├── grounding.ts
│   │   ├── plan.ts
│   │   ├── pricing.test.ts
│   │   └── pricing.ts
│   ├── functions/
│   │   ├── accuracySummary.ts
│   │   ├── findings.ts
│   │   ├── firmObservations.test.ts
│   │   ├── firmObservations.ts
│   │   ├── functions.test.ts
│   │   ├── homeSummary.ts
│   │   ├── index.ts
│   │   ├── operationsSummary.ts
│   │   ├── outcomes.ts
│   │   ├── shellCounts.ts
│   │   ├── sourceDocument.ts
│   │   ├── tourFirm.test.ts
│   │   └── tourFirm.ts
│   ├── mcp/
│   │   ├── __snapshots__/
│   │   │   └── mcp.test.ts.snap
│   │   ├── evidence.ts
│   │   ├── mcp.test.ts
│   │   ├── rpc.ts
│   │   └── tools.ts
│   ├── operations/
│   │   ├── operations.test.ts
│   │   └── record.ts
│   ├── rubric/
│   │   ├── load.test.ts
│   │   ├── load.ts
│   │   └── seedWorkspace.ts
│   ├── seed/
│   │   ├── barriers.ts
│   │   ├── firms.ts
│   │   ├── groundTruth.test.ts
│   │   ├── history.ts
│   │   ├── idle.test.ts
│   │   ├── idle.ts
│   │   ├── rejections.test.ts
│   │   ├── rejections.ts
│   │   ├── reset.ts
│   │   ├── seed.test.ts
│   │   ├── seedKeys.ts
│   │   ├── showcase.ts
│   │   └── … and 5 more files
│   ├── signals/
│   │   ├── apply.test.ts
│   │   ├── apply.ts
│   │   ├── run.test.ts
│   │   └── run.ts
│   ├── access.ts
│   ├── barrier.test.ts
│   ├── errors.ts
│   ├── http.test.ts
│   ├── http.ts
│   ├── ontologyDoc.test.ts
│   ├── promptFreeze.test.ts
│   ├── testing.ts
│   └── trustClaims.test.ts
├── shared/
│   ├── rubric/
│   │   ├── __fixtures__/
│   │   │   ├── advisoryRubric.ts
│   │   │   └── toyRubric.ts
│   │   ├── __oracle__/
│   │   │   └── legacyRubricV2.ts
│   │   ├── catalog.ts
│   │   ├── definition.ts
│   │   ├── engine.test.ts
│   │   ├── engine.ts
│   │   ├── firm.ts
│   │   ├── leak.test.ts
│   │   ├── parity.test.ts
│   │   ├── traitValue.ts
│   │   ├── types.ts
│   │   ├── workspace.test.ts
│   │   └── workspace.ts
│   ├── workspaces/
│   │   ├── advisoryAcquisitions.ts
│   │   ├── advisoryVocab.ts
│   │   └── types.ts
│   ├── accessPolicy.test.ts
│   ├── accessPolicy.ts
│   ├── actionParams.ts
│   ├── activeScreening.ts
│   ├── activityFeed.test.ts
│   ├── activityFeed.ts
│   ├── axisLabels.test.ts
│   ├── axisLabels.ts
│   ├── axisRows.test.ts
│   ├── axisRows.ts
│   ├── axisState.test.ts
│   ├── axisState.ts
│   └── … and 41 more files
├── src/
│   ├── about/
│   │   ├── AboutPage.module.css
│   │   ├── AboutPage.tsx
│   │   ├── ArchitectureDiagram.module.css
│   │   ├── ArchitectureDiagram.tsx
│   │   ├── DocLayout.module.css
│   │   ├── DocLayout.tsx
│   │   ├── TrustPage.module.css
│   │   ├── TrustPage.tsx
│   │   └── facts.ts
│   ├── accuracy/
│   │   ├── AccuracyPage.module.css
│   │   ├── AccuracyPage.tsx
│   │   ├── BreakdownTable.module.css
│   │   ├── BreakdownTable.tsx
│   │   ├── EvalsPanel.module.css
│   │   ├── EvalsPanel.tsx
│   │   ├── OperationsPanel.module.css
│   │   ├── OperationsPanel.tsx
│   │   ├── OutcomesPanel.module.css
│   │   ├── OutcomesPanel.tsx
│   │   ├── accuracyModel.test.ts
│   │   ├── accuracyModel.ts
│   │   └── … and 3 more files
│   ├── compliance/
│   │   ├── CompliancePage.module.css
│   │   ├── CompliancePage.tsx
│   │   └── complianceModel.ts
│   ├── components/
│   │   ├── ErrorBoundary.tsx
│   │   ├── ErrorPanel.module.css
│   │   ├── ErrorPanel.tsx
│   │   ├── Loading.module.css
│   │   ├── Loading.tsx
│   │   ├── NotFound.tsx
│   │   ├── Term.module.css
│   │   └── Term.tsx
│   ├── data/
│   │   ├── AdapterContext.ts
│   │   ├── README.md
│   │   ├── RubricProvider.test.tsx
│   │   ├── RubricProvider.tsx
│   │   ├── adapter.test.ts
│   │   ├── adapter.ts
│   │   ├── firmObservations.ts
│   │   ├── hooks.adapter.test.tsx
│   │   ├── hooks.test.ts
│   │   ├── hooks.ts
│   │   ├── ontology.ts
│   │   ├── persona.ts
│   │   └── … and 5 more files
│   ├── desk/
│   │   ├── firmDesk/
│   │   │   ├── AgentRunStrip.module.css
│   │   │   ├── AgentRunStrip.tsx
│   │   │   ├── AxisGrid.module.css
│   │   │   ├── AxisGrid.tsx
│   │   │   ├── DecisionBar.module.css
│   │   │   ├── DecisionBar.tsx
│   │   │   ├── DecisionMemory.module.css
│   │   │   ├── DecisionMemory.tsx
│   │   │   ├── DeskPage.module.css
│   │   │   ├── DeskPage.tsx
│   │   │   ├── DeskStates.module.css
│   │   │   ├── DeskStates.tsx
│   │   │   └── … and 53 more files
│   │   ├── activeScreening.ts
│   │   ├── axisState.ts
│   │   ├── desk.test.ts
│   │   ├── deskDefaults.ts
│   │   ├── deskPanelState.ts
│   │   ├── driftReview.ts
│   │   ├── findingActions.ts
│   │   ├── glossary.ts
│   │   ├── mandateFirms.ts
│   │   ├── pipelineBuckets.ts
│   │   ├── pipelineRows.ts
│   │   ├── queue.ts
│   │   └── … and 9 more files
│   ├── export/
│   │   ├── ExportMenu.module.css
│   │   ├── ExportMenu.tsx
│   │   ├── download.ts
│   │   ├── fetchFindings.test.ts
│   │   ├── fetchFindings.ts
│   │   ├── workbook.test.ts
│   │   └── workbook.ts
│   ├── home/
│   │   ├── ActivityFeed.module.css
│   │   ├── ActivityFeed.tsx
│   │   ├── Headline.module.css
│   │   ├── Headline.tsx
│   │   ├── HomePage.module.css
│   │   ├── HomePage.tsx
│   │   ├── IntroCard.module.css
│   │   ├── IntroCard.tsx
│   │   ├── MetricRow.module.css
│   │   ├── MetricRow.tsx
│   │   ├── NeedsYou.module.css
│   │   ├── NeedsYou.tsx
│   │   └── … and 20 more files
│   ├── lookalikes/
│   │   ├── ApprovedLookalikes.module.css
│   │   ├── ApprovedLookalikes.tsx
│   │   ├── LookalikeList.module.css
│   │   ├── LookalikeList.tsx
│   │   ├── MoreLikeThis.module.css
│   │   └── MoreLikeThis.tsx
│   ├── mandates/
│   │   ├── FacetPicker.module.css
│   │   ├── FacetPicker.tsx
│   │   ├── MandateCard.module.css
│   │   ├── MandateCard.tsx
│   │   ├── MandatePage.module.css
│   │   ├── MandatePage.tsx
│   │   ├── NewMandateForm.module.css
│   │   ├── NewMandateForm.tsx
│   │   ├── SearchPage.module.css
│   │   ├── SearchPage.tsx
│   │   ├── facetModel.test.ts
│   │   ├── facetModel.ts
│   │   └── mandateModel.ts
│   ├── pipeline/
│   │   ├── Filters.module.css
│   │   ├── Filters.tsx
│   │   ├── FirmCards.module.css
│   │   ├── FirmCards.tsx
│   │   ├── FirmDetail.module.css
│   │   ├── FirmDetail.tsx
│   │   ├── FirmList.tsx
│   │   ├── FirmTable.module.css
│   │   ├── FirmTable.tsx
│   │   ├── FitCell.module.css
│   │   ├── FitCell.tsx
│   │   ├── PipelinePage.module.css
│   │   └── … and 8 more files
│   ├── review/
│   │   ├── DriftActions.module.css
│   │   ├── DriftActions.tsx
│   │   ├── DriftDetail.module.css
│   │   ├── DriftDetail.tsx
│   │   ├── DriftList.module.css
│   │   ├── DriftList.tsx
│   │   ├── ReviewPage.module.css
│   │   ├── ReviewPage.tsx
│   │   ├── SignalsSection.module.css
│   │   ├── SignalsSection.tsx
│   │   ├── driftModel.test.ts
│   │   ├── driftModel.ts
│   │   ├── signalsModel.test.ts
│   │   └── signalsModel.ts
│   ├── rules/
│   │   ├── ActiveRules.module.css
│   │   ├── ActiveRules.tsx
│   │   ├── DeclinedRules.module.css
│   │   ├── DeclinedRules.tsx
│   │   ├── ProposeRulesButton.module.css
│   │   ├── ProposeRulesButton.tsx
│   │   ├── ProposedRulePanel.module.css
│   │   ├── ProposedRulePanel.tsx
│   │   ├── RuleChanges.module.css
│   │   ├── RuleChanges.tsx
│   │   ├── RuleEvidence.module.css
│   │   ├── RuleEvidence.tsx
│   │   └── … and 8 more files
│   ├── shell/
│   │   ├── AppShell.module.css
│   │   ├── AppShell.tsx
│   │   ├── CommandPalette.module.css
│   │   ├── CommandPalette.tsx
│   │   ├── PersonaSwitcher.module.css
│   │   ├── PersonaSwitcher.test.tsx
│   │   ├── PersonaSwitcher.tsx
│   │   ├── ShortcutsOverlay.module.css
│   │   ├── ShortcutsOverlay.tsx
│   │   ├── Sidebar.module.css
│   │   ├── Sidebar.tsx
│   │   ├── StatusBar.module.css
│   │   └── … and 18 more files
│   ├── styles/
│   │   ├── base.css
│   │   └── tokens.css
│   ├── tearsheet/
│   │   ├── TearSheetPage.module.css
│   │   ├── TearSheetPage.tsx
│   │   ├── tearSheetModel.test.ts
│   │   └── tearSheetModel.ts
│   ├── tour/
│   │   ├── TourCard.module.css
│   │   ├── TourCard.tsx
│   │   ├── TourProvider.tsx
│   │   ├── placement.test.ts
│   │   ├── placement.ts
│   │   ├── tourContext.ts
│   │   ├── tourModel.test.ts
│   │   ├── tourModel.ts
│   │   ├── tourSteps.ts
│   │   └── useAnchor.ts
│   ├── ui/
│   │   ├── Button.module.css
│   │   ├── Button.tsx
│   │   ├── Chip.module.css
│   │   ├── Chip.tsx
│   │   ├── ConfidenceBars.module.css
│   │   ├── ConfidenceBars.tsx
│   │   ├── EmptyState.module.css
│   │   ├── EmptyState.tsx
│   │   ├── Field.module.css
│   │   ├── Field.tsx
│   │   ├── Kbd.module.css
│   │   ├── Kbd.tsx
│   │   └── … and 29 more files
│   ├── RouteError.tsx
│   ├── Titled.tsx
│   ├── chunkReload.test.ts
│   ├── chunkReload.ts
│   ├── index.css
│   ├── main.tsx
│   ├── router.tsx
│   └── vite-env.d.ts
├── worker/
│   ├── stubs/
│   │   └── cloudflare-workers.ts
│   ├── cloudflare-workers.d.ts
│   ├── crons.ts
│   ├── index.test.ts
│   ├── index.ts
│   ├── no-pglite.ts
│   ├── rateLimit.ts
│   ├── scheduled.test.ts
│   └── schemaGate.test.ts
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .nvmrc
├── LICENSE
├── README.md
├── eslint.config.mjs
├── index.html
├── package-lock.json
├── package.json
├── playwright.config.ts
├── prettier.config.js
└── … and 5 more files
```
