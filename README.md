# Awesome Regulation as Code

A curated list of open source tools, open standards, open data and research for machine-readable, executable and formally checked financial regulation.

Financial rules are usually published as long documents written for people: a regulator writes a rule, and every bank, broker or fund then reads it, interprets it and builds its own systems to follow it and report on it. "Regulation as code" means publishing or rewriting those rules in a form that a computer can also read and run: a data model that says exactly which fields a trade report must contain, a program that computes a tax or a capital ratio the same way the legal text does, a set of validation checks that a regulatory filing must pass, or a proof that a decision follows from the rule. The aim is that the rule, the report and the check all come from one shared, testable source, so that firms and regulators reach the same answer from the same text. This list collects the open projects, standards, data sources and papers in that area, with a focus on financial services.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Financial data models and reporting languages](#financial-data-models-and-reporting-languages)
- [Rules-as-code languages and engines](#rules-as-code-languages-and-engines)
- [Decision models and rule engines](#decision-models-and-rule-engines)
- [Formal verification](#formal-verification)
- [Legal document standards](#legal-document-standards)
- [Legislation and regulation data](#legislation-and-regulation-data)
- [Regulatory reporting standards and programmes](#regulatory-reporting-standards-and-programmes)
- [Reporting and filing tools](#reporting-and-filing-tools)
- [Controls as code](#controls-as-code)
- [Research and reports](#research-and-reports)
- [Related lists](#related-lists)

## Financial data models and reporting languages

- [CDM documentation](https://cdm.finos.org/) - Documentation site for the FINOS Common Domain Model, covering its product, event and regulatory reporting components.
- [Common Domain Model](https://github.com/finos/common-domain-model) - FINOS open standard model of financial products, trades and their lifecycle events, distributed as code in several languages.
- [FINOS Open RegTech SIG](https://github.com/finos/open-regtech-sig) - FINOS special interest group for open source approaches to regulatory and compliance problems in financial services.
- [ISDA Common Domain Model](https://www.isda.org/isda-solutions-infohub/cdm/) - ISDA information hub for the CDM, the derivatives industry's machine-readable representation of trade events and processes.
- [ISDA Digital Regulatory Reporting](https://www.isda.org/isda-solutions-infohub/isda-digital-regulatory-reporting/) - Industry programme that encodes derivatives trade reporting rules (for example CFTC, EMIR and ASIC) as executable code built on the CDM.
- [Morphir](https://github.com/finos/morphir) - FINOS project for representing business logic, including regulatory calculations, as a shared intermediate representation that can be generated into several languages.
- [Morphir examples](https://github.com/finos/morphir-examples) - Example Morphir models, including a sample of the Liquidity Coverage Ratio regulatory calculation.
- [Open Reg Tech US LCR](https://github.com/finos/open-reg-tech-us-lcr) - FINOS implementation of the US Liquidity Coverage Ratio rule (12 CFR Part 249) as executable Morphir/Elm code with tests.
- [Rune DSL](https://github.com/finos/rune-dsl) - Domain-specific language, grammar and default code generators used to write the CDM and Digital Regulatory Reporting rules (formerly Rosetta DSL).

## Rules-as-code languages and engines

- [Blawx](https://github.com/Lexpedite/blawx) - Web-based visual tool for encoding rules as code and getting explained answers from them.
- [Catala](https://github.com/CatalaLang/catala) - Programming language for literate, line-by-line translation of legislative text into executable code, used for tax and benefits law.
- [Catala book](https://book.catala-lang.org/) - Official book for the Catala language, covering the user guide, reference guide and literate programming workflow.
- [Catala examples](https://github.com/CatalaLang/catala-examples) - Collection of Catala programs, including French benefit computations and sections of the US Internal Revenue Code.
- [L4 logic program](https://github.com/smucclaw/l4-lp) - Semantics, rule engine and in-browser IDE for L4, a domain-specific language for legal and business rules.
- [Logical English 2](https://github.com/LogicalContractsOrg/LogicalEnglish2) - Language for writing rules, contracts and regulations in structured English that a computer can run and explain.
- [Mlang](https://github.com/MLanguage/mlang) - Compiler for the M language used by the French tax administration to compute income tax.
- [OpenFisca core](https://github.com/openfisca/openfisca-core) - Engine for writing tax and benefit legislation as code and computing its effects on households and firms.
- [OpenFisca country template](https://github.com/openfisca/country-template) - Starter repository for modelling a jurisdiction's tax and benefit rules in OpenFisca.

## Decision models and rule engines

- [Apache KIE](https://github.com/apache/incubator-kie) - Apache project that hosts Drools, a rule engine with a DMN implementation used for business and compliance rules.
- [DMN specification](https://www.omg.org/spec/DMN/) - Object Management Group standard (Decision Model and Notation) for describing decision logic, including the FEEL expression language.
- [DMN TCK](https://github.com/dmn-tck/tck) - Technology Compatibility Kit of test cases for checking that DMN engines follow the specification.
- [FEEL Scala](https://github.com/camunda/feel-scala) - Parser and interpreter for FEEL, the expression language used in DMN decision tables.
- [regulog](https://github.com/esploro-group/regulog) - Compliance checks for AI agent frameworks that evaluate rules as Datalog and record derivations as an audit trail (maintained by the list authors).

## Formal verification

- [carveout](https://github.com/esploro-group/carveout) - Rule checker that answers compliant, violation, escalate or not applicable for a proposed financial action, citing the verbatim provision behind each finding, with decisions optionally checked by the Lean 4 kernel (maintained by the list authors).
- [Catala formalization](https://github.com/CatalaLang/catala-formalization) - Rocq mechanised proofs about the small-step semantics underlying the Catala language.
- [Lean 4](https://lean-lang.org/) - Functional programming language and interactive theorem prover that can be used to state rules formally and check proofs about them.
- [lexcore](https://github.com/esploro-group/lexcore) - Library of financial regulation provisions pinned to their verbatim official text by sha256 and checked weekly for changes, with some rules formalised in Lean 4 (maintained by the list authors).
- [Rocq](https://rocq-prover.org/) - Interactive theorem prover (formerly Coq), used among other things for mechanised proofs about the Catala language.

## Legal document standards

- [Akoma Ntoso](https://www.akomantoso.org/) - XML vocabulary for parliamentary, legislative and judicial documents, standardised at OASIS as LegalDocML.
- [Akoma Ntoso schema repository](https://github.com/oasis-open/legaldocml-akomantoso) - OASIS repository of Akoma Ntoso schema files, examples and documentation.
- [Akoma Ntoso vocabulary specification](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html) - OASIS specification of the Akoma Ntoso version 1.0 core vocabulary.
- [Bluebell](https://github.com/laws-africa/bluebell) - Parser that converts structured plain text into Akoma Ntoso 3 documents.
- [Cobalt](https://github.com/laws-africa/cobalt) - Python library for working with Akoma Ntoso documents.
- [Indigo](https://github.com/laws-africa/indigo) - Platform for capturing, managing and publishing legislation in Akoma Ntoso.
- [LegalRuleML core specification](https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/legalruleml-core-spec-v1.0.html) - OASIS standard for representing legal norms, such as obligations, permissions and exceptions, in XML.
- [LegalRuleML examples](https://github.com/oasis-tcs/legalruleml) - OASIS technical committee repository of LegalRuleML examples.

## Legislation and regulation data

- [CELLAR](https://op.europa.eu/en/web/cellar) - Repository of the EU Publications Office that holds EU legal documents and metadata, including EUR-Lex content.
- [eCFR API](https://www.ecfr.gov/developers/documentation/api/v1) - API for the Electronic Code of Federal Regulations, including point-in-time versions of US federal financial regulations.
- [EU Publications Office SPARQL endpoint](https://publications.europa.eu/webapi/rdf/sparql) - SPARQL endpoint for querying CELLAR metadata about EU legislation as linked data.
- [Federal Register API](https://www.federalregister.gov/developers/documentation/api/v1) - API for US Federal Register documents, including proposed and final rules from financial regulators.
- [GovInfo API](https://github.com/usgpo/api) - US Government Publishing Office API documentation for GovInfo content, including the Code of Federal Regulations.
- [legislation.gov.uk API](https://www.legislation.gov.uk/developer) - Developer documentation for UK legislation as XML, Akoma Ntoso and linked data, including the Financial Services and Markets Act.
- [Lex](https://github.com/i-dot-ai/lex) - Experimental UK legislation API with semantic search and Model Context Protocol access, from the UK government's i.AI team.
- [regllm](https://github.com/esploro-group/regllm) - Command-line tool that reads regulation from eCFR, EUR-Lex, legislation.gov.uk, other official sources or local files and turns it into fine-tuning and test data for language models, each record citing its provision and a hash of the source text, and writes a grader that scores model answers the same way on every fine-tuning service (maintained by the list authors).

## Regulatory reporting standards and programmes

- [Bank of England Transforming Data Collection](https://www.bankofengland.co.uk/prudential-regulation/transforming-data-collection) - Bank of England programme page for joint work with the FCA on modernising regulatory data collection.
- [EBA DPM data dictionary](https://www.eba.europa.eu/risk-and-data-analysis/reporting/dpm-data-dictionary) - European Banking Authority Data Point Model dictionary that defines the data points in EU supervisory reporting.
- [EBA reporting framework 4.0](https://www.eba.europa.eu/risk-and-data-analysis/reporting/reporting-frameworks/reporting-framework-40) - EBA release page for a supervisory reporting framework, including DPM, XBRL taxonomy and validation rules.
- [ECB Integrated Reporting Framework](https://www.ecb.europa.eu/stats/ecb_statistics/reporting/IReF/html/index.en.html) - European Central Bank project to integrate banks' statistical reporting into a single standardised framework.
- [EIOPA DPM and XBRL](https://www.eiopa.europa.eu/tools-and-data/supervisory-reporting-dpm-and-xbrl_en) - Data Point Model and XBRL taxonomies for insurance and pension supervisory reporting in the EU.
- [ESMA EMIR reporting](https://www.esma.europa.eu/data-reporting/emir-reporting) - ESMA page for derivatives reporting under EMIR, including validation rules and ISO 20022 XML schemas.
- [ESMA European Single Electronic Format](https://www.esma.europa.eu/issuer-disclosure/electronic-reporting) - ESMA page for ESEF, the Inline XBRL format for listed companies' annual financial reports in the EU.
- [ESMA MiFIR reporting](https://www.esma.europa.eu/data-reporting/mifir-reporting) - ESMA page for transaction and reference data reporting under MiFIR, including schemas and validation rules.
- [FCA digital regulatory reporting](https://www.fca.org.uk/innovation/regtech/digital-regulatory-reporting) - FCA page on its pilots for turning reporting requirements into machine-readable and executable code.
- [FCA Transforming Data Collection](https://www.fca.org.uk/firms/transforming-data-collection) - FCA page on the joint programme with the Bank of England to change how regulatory data is defined and collected.
- [GLEIF API](https://www.gleif.org/en/lei-data/gleif-api) - Open API for Legal Entity Identifier records used to identify parties in regulatory reports.
- [IRS Modernized e-File schemas and business rules](https://www.irs.gov/e-file-providers/modernized-e-file-mef-schemas-and-business-rules) - US Internal Revenue Service XML schemas and machine-checkable business rules for electronic tax filings.
- [SDMX](https://sdmx.org/) - Statistical Data and Metadata eXchange standard used by central banks and international bodies for statistical data reporting.
- [XBRL specifications](https://specifications.xbrl.org/) - XBRL International index of the XBRL, Inline XBRL, formula and related specifications used in regulatory filings.

## Reporting and filing tools

- [Arelle](https://github.com/Arelle/Arelle) - Open source XBRL platform for validating, viewing and processing XBRL and Inline XBRL reports.
- [Arelle EDGAR plugin](https://github.com/Arelle/EDGAR) - SEC-maintained Arelle plugin that applies EDGAR Filer Manual validation and viewers to SEC filings.
- [Arelle iXBRL Viewer](https://github.com/Arelle/ixbrl-viewer) - Browser viewer for inspecting the tagged data in Inline XBRL reports.
- [dpmcore](https://github.com/Meaningful-Data/dpmcore) - Python library implementing the DPM 2.0 Refit standard for EU regulatory reporting, with an ORM, services layer and REST API.
- [DQC US rules](https://github.com/DataQualityCommittee/dqc_us_rules) - XBRL US Data Quality Committee validation rules for US GAAP filings, published as executable rule sets.
- [EdgarTools](https://github.com/dgunning/edgartools) - Python library for reading SEC EDGAR filings, including XBRL financial data.
- [FinCEN BSA E-Filing](https://github.com/moov-io/fincen) - Go library and service for reading, writing and validating FinCEN Bank Secrecy Act e-filing forms.
- [HMDA Platform](https://github.com/cfpb/hmda-platform) - Consumer Financial Protection Bureau backend for submitting and validating Home Mortgage Disclosure Act data.
- [py-xbrl](https://github.com/manusimidt/py-xbrl) - Python parser for XBRL and Inline XBRL files.
- [pysdmx](https://github.com/bis-med-it/pysdmx) - Python library for working with SDMX, from the Bank for International Settlements.
- [XULE](https://github.com/xbrlus/xule) - XBRL processor and rule language for business rules, rendering and custom reports, used for the DQC rules.

## Controls as code

- [FINOS Common Cloud Controls](https://github.com/finos/common-cloud-controls) - Open standard of cybersecurity, resilience and compliance controls for public cloud services used in financial services.
- [Lula](https://github.com/defenseunicorns/lula) - Tool for managing compliance controls as code in Git repositories through pull requests and reviews.
- [OSCAL](https://github.com/usnistgov/OSCAL) - NIST Open Security Controls Assessment Language, machine-readable formats for control catalogues, baselines and assessments.
- [OSCAL content](https://github.com/usnistgov/oscal-content) - NIST SP 800-53 control catalogues and other example content in OSCAL formats.

## Research and reports

- [A Modern Compiler for the French Tax Code](https://arxiv.org/abs/2011.07966) - Paper (CC 2021) describing Mlang, a compiler with formal semantics for the French income tax computation.
- [Catala: A Programming Language for the Law](https://arxiv.org/abs/2103.03198) - Paper (ICFP 2021) introducing Catala and its default-logic semantics for statutes.
- [Cracking the Code: Rulemaking for humans and machines](https://oecd-opsi.org/publications/cracking-the-code/) - OECD Observatory of Public Sector Innovation report on rules as code in government.
- [Programming Languages and Law: A Research Agenda](https://arxiv.org/abs/2206.14879) - Paper (CSLAW 2022) setting out research directions for applying programming language methods to law.
- [Rules as Code in New Zealand](https://www.digital.govt.nz/standards-and-guidance/technology-and-architecture/rules-as-code) - New Zealand government guidance on writing rules so that they can be consumed by machines.
- [Transforming data collection from the UK financial sector](https://www.bankofengland.co.uk/news/2021/february/data-collection-transformation-plan) - Bank of England 2021 plan for modernising regulatory data collection, including rules written as code.
- [Type-Checked Compliance](https://arxiv.org/abs/2604.01483) - Preprint on auto-formalising financial compliance policies into Lean 4 and checking agent actions against them.

## Related lists

- [awesome-compliance](https://github.com/theopenlane/awesome-compliance) - Compliance resources, libraries and tooling.
- [awesome-legal-data](https://github.com/openlegaldata/awesome-legal-data) - Datasets and resources for legal text processing.
- [awesome-legal-nlp](https://github.com/maastrichtlawtech/awesome-legal-nlp) - Legal natural language processing resources.
- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Libraries and resources for quantitative finance.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by esploro-group, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
