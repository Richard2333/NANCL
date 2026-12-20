NO-ANT + NO-CLOSEWEIGHT License (NANCL-1.1)
SPDX-License-Identifier: LicenseRef-NANCL-1.1

Upstream credit: this license is a modified version of the MIT + NO CLAUDE
License (MITNC-1.0) by The Shop (https://github.com/the-shop/mitnc).
Copyright (c) 2026 The Shop for the original license. The Shop did not
write, and does not endorse, this modified version. The MITNC name and
SPDX identifier are not used to identify this license.

Permission is hereby granted, free of charge, to any person or entity —
EXCEPT any Excluded Party defined below — obtaining a copy of this
software, source code, research, prose, documentation, benchmarks,
datasets, weights, configurations, and associated files (the "Work"),
to deal in the Work without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Work, and to permit persons to whom the Work
is furnished to do so, subject to the following conditions:

1. NOTICE, FLOW-DOWN, AND BUILT CODE.
   The above copyright notice, this permission notice, Sections 2
   (EXCLUSIONS AND RESERVATION OF RIGHTS) and 3 (NO-ANT AND
   NO-CLOSEWEIGHT PROPAGATION) shall be included in all copies or
   substantial portions of the Work. Any redistribution, sublicense, or
   derivative work (including trained weights, datasets, or benchmarks
   derived from the Work), and any Built Code (as defined in Section 3.1),
   must remain subject to Sections 2 and 3. Any purported license or
   sublicense to an Excluded Party is void.

2. NO-ANT AND NO-CLOSEWEIGHT EXCLUSION AND RESERVATION OF RIGHTS.
   This Section 2 is a limitation on the scope of the license grant and
   an express reservation of all rights against Excluded Parties,
   including an express machine-readable and contractual opt-out from
   text and data mining (including under Article 4(3) of EU Directive
   2019/790 and equivalent laws worldwide). No license, permission, or
   right of any kind under copyright, patent, or otherwise is granted
   to any Excluded Party.

2.1 Definitions. For purposes of this Section 2:

   (a) "Affiliate" means any entity that controls, is controlled by, or
       is under common control with a party, where "control" means
       ownership of more than 50% of voting interests or the direct
       power to direct management or policies.

   (b) "Anthropic Excluded Party" means:

       (i)   Anthropic, PBC, its successors and assigns, and any
             Affiliate of Anthropic, PBC;

       (ii)  any officer, director, employee, contractor, or agent when
             acting for, on behalf of, or at the direction of Anthropic,
             PBC or its Affiliates; and

       (iii) any crawler, scraper, training pipeline, evaluation harness,
             model, product, service, or automated system owned, operated,
             or controlled by Anthropic, PBC or its Affiliates (including
             without limitation Claude, Claude Code, ClaudeBot, Claude-Web,
             Claude-User, Claude-SearchBot, anthropic-ai, and any successor
             or internal research model) to the extent operating for the
             benefit of Anthropic, PBC or its Affiliates.

   (c) "AI Technology Company" means:

       (i)   any legal entity (other than a natural person) that, as a
             principal or material part of its business or mission,
             directly or through an Affiliate, researches, develops,
             trains, releases, deploys, distributes, or commercially
             provides AI models, foundation models, generative AI systems,
             AI agents, or AI services; and

       (ii)  any Affiliate, successor, or assign of an entity described in
             clause (i).

       A person or entity that merely uses AI tools in its own operations,
       without engaging in any activity described in clause (i), is not
       an AI Technology Company.

   (d) "Open-Weight License" means a publicly available license that
       permits use, reproduction, modification, and redistribution of
       the model and its weights, including for commercial purposes, and
       does not limit such use to research, evaluation, or other
       non-commercial purposes.

   (e) "Frontier Model" means a general-purpose AI model developed by
       the AI Technology Company or an Affiliate that, as of the date of
       the relevant act of use, is the most advanced general-purpose model
       that the company or its Affiliate has publicly released, publicly
       announced, or deployed, as documented in the company's public model
       card, technical report, release announcement, or other public
       materials. A model is not a Frontier Model if it is a fine-tune,
       distillation, adapter, or other derivative of a third-party model.

   (f) "Open-Weight Release" means the public release by an AI Technology
       Company or an Affiliate of the complete trained weights of a
       Frontier Model developed by that company or an Affiliate, where:

       (i)   the weights are available for download by any member of the
             public without payment or individual negotiation, subject
             only to acceptance of an Open-Weight License; account
             registration or click-through acceptance solely to accept
             that license does not defeat public availability;

       (ii)  the release is under an Open-Weight License; and

       (iii) the release is not merely an API, hosted service, model card,
             benchmark, evaluation result, training code, adapter, or a
             smaller or derivative model, and the complete trained weights
             of the Frontier Model itself are released.

   (g) "Open-Frontier Condition" means that, as of the date of the
       relevant act of use, the AI Technology Company or an Affiliate has
       made an Open-Weight Release of the company's current Frontier Model,
       and the released weights remain publicly available under the
       Open-Weight License as of that date. The company's current Frontier
       Model is the Frontier Model that is most advanced as of that date.
       If two or more models are tied as the most advanced, this condition
       must be satisfied for each of them.

   (h) "Restricted AI Technology Company" means any AI Technology Company
       that does not satisfy the Open-Frontier Condition as of the date of
       the relevant act of use.

   (i) "Excluded Party" means any Anthropic Excluded Party or Restricted
       AI Technology Company.

2.2 NO-ANT Exclusion (Anthropic). This Section 2.2 is the "NO-ANT
   Exclusion." The exclusion of Anthropic Excluded Parties is absolute.
   No open-weight release of any model, and no other provision of this
   license, waives, suspends, conditions, or limits the exclusion of any
   Anthropic Excluded Party.

2.3 NO-CLOSEWEIGHT Exclusion (AI Technology Companies); Conditional
   Open-Frontier Exception. This Section 2.3 is the "NO-CLOSEWEIGHT
   Exclusion."

   (a) No license, permission, or right of any kind is granted to any
       Restricted AI Technology Company.

   (b) An AI Technology Company that satisfies the Open-Frontier Condition
       may use the Work only while that condition remains satisfied and
       only in compliance with this license. Satisfaction of the condition
       is a condition precedent to, and a continuing condition of,
       permission to use the Work; it must be satisfied for each act of use
       and is not a one-time eligibility determination.

   (c) Permission under this Section 2.3 is:

       (i)   conditional and non-vested;

       (ii)  limited to the AI Technology Company and those of its
             Affiliates that also satisfy the Open-Frontier Condition; and

       (iii) automatically terminated, without notice, for future acts of
             use when the Open-Frontier Condition ceases to be satisfied,
             including when the company or an Affiliate publicly releases,
             announces, or deploys a more advanced Frontier Model whose
             complete weights are not publicly available under an
             Open-Weight License, or when the released weights cease to be
             publicly available under that license.

   (d) A later Open-Weight Release of the then-current Frontier Model may
       restore permission prospectively, but does not cure, excuse, or
       retroactively authorize any use during a period in which the
       Open-Frontier Condition was not satisfied.

   (e) The AI Technology Company bears the burden of demonstrating that
       it satisfies the Open-Frontier Condition for each act of use.

2.4 Excluded Uses. All rights are reserved against any Excluded Party
   with respect to accessing, copying, crawling, scraping, indexing,
   ingesting, training on, pretraining on, post-training on, fine-tuning
   on, reinforcing on, distilling from, evaluating on, benchmarking on,
   generating synthetic data from, modifying, distributing, or otherwise
   using the Work — in whole or in part, whether source code, research,
   prose, documentation, benchmarks, datasets, weights, prompts,
   configurations, or any other material — for any work or purpose
   whatsoever, including model training, algorithmic or compute-multiplier
   research, safety or alignment evaluation, software development, coding
   assistance, data generation, commercial products, or internal research.

2.5 No Pass-Through; Independent Users.

   (a) No licensee may sublicense, transfer, sell, or knowingly provide
       the Work, Built Code, or any derivative work, dataset, or weights
       derived from either to an Excluded Party.

   (b) No AI Technology Company may use the Work through an Affiliate,
       contractor, agent, or other intermediary to avoid the Open-Frontier
       Condition. Any such use is a breach of this license by that AI
       Technology Company.

   (c) Merely hosting or publishing the Work on a public repository or
       website does not breach this Section 2.5.

   (d) Nothing in this Section 2 restricts independent third-party
       licensees from using the Work with their own chosen tools or
       services for their own purposes, provided that such use grants no
       license or right of any kind to an Excluded Party and is not for
       the benefit of an Excluded Party. However, such use grants no
       license or right of any kind to an Excluded Party to retain, train
       on, evaluate on, distill from, or otherwise use the Work. An AI
       Technology Company may not rely on this Section 2.5(d) to use the
       Work through an Affiliate, contractor, agent, or other intermediary
       to avoid the Open-Frontier Condition.

2.6 Termination and Severability.

   (a) Any violation of Section 2 or 3 automatically terminates the
       breaching party's rights under this license without affecting the
       rights of compliant downstream recipients. Rights of an AI Technology
       Company also terminate automatically as provided in Section 2.3(c).

   (b) A licensee that is not an Excluded Party and that cures an
       unintentional breach within 30 days of written notice has its rights
       reinstated.

   (c) If any part of Section 2 or 3 is held unenforceable, no license or
       right is granted to any Excluded Party to the maximum extent permitted
       by law, and all remaining provisions remain in full effect.

3. NO-ANT AND NO-CLOSEWEIGHT PROPAGATION.

3.1 Definitions. For purposes of this Section 3:

   (a) "Built Code" means any source code, object code, executable,
       library, application programming interface, model, weights, dataset,
       benchmark, configuration, documentation, or other material, in whole
       or in part, that is:

       (i)   created, generated, compiled, linked, translated, modified,
             extended, adapted, or otherwise developed by using the Work,
             or any portion of it, including by executing, processing,
             ingesting, or using the Work as a template, scaffold,
             dependency, or development input;

       (ii)  incorporates, links to, calls, wraps, or is derived from the
             Work or any portion of it; or

       (iii) generated by an AI model, coding assistant, agent, or other
             automated system that is given access to, or that ingests,
             the Work or any portion of it.

       Built Code includes new code that adds functionality and contains
       no literal copy of the Work. Built Code also includes any
       modification, further development, or other work built using Built
       Code. For purposes of Sections 2 and 3, Built Code is deemed part
       of the Work.

   (b) "Propagation Recipient" means any person or entity that receives,
       accesses, or acquires Built Code.

3.2 Condition of Use. Use of the Work to create, generate, or develop
   Built Code is permitted only on the condition that the licensee
   complies with this Section 3. The obligations in this Section 3 are
   conditions of the license, not merely covenants.

3.3 License and Downstream Application.

   (a) Every licensee that creates or develops Built Code must license the
       Built Code under this license, without changing, waiving, or
       narrowing the NO-ANT or NO-CLOSEWEIGHT exclusions. The licensee must
       include this license and the copyright notice with every copy,
       distribution, or making available of the Built Code.

   (b) Every Propagation Recipient receives Built Code under this license
       and is bound by Sections 2 and 3, including the NO-ANT and
       NO-CLOSEWEIGHT exclusions. A Propagation Recipient may not use,
       copy, modify, distribute, deploy, or otherwise exploit Built Code
       except in compliance with this license.

   (c) This Section 3 applies whether Built Code is distributed alone,
       with other code, as part of a larger work, or through a repository,
       package registry, hosted service, API, or other channel.

   (d) No licensee may use a separate license, contract, technical
       restriction, corporate structure, repository boundary, or other
       measure to prevent this Section 3 from applying to Built Code or to
       restrict, evade, or nullify the NO-ANT or NO-CLOSEWEIGHT exclusions.

   (e) Copyright in Built Code remains with its author. This Section 3
       does not assign copyright; it imposes a condition of the license on
       the use of the Work and Built Code.

   (f) No additional terms may be imposed on Built Code that restrict the
       rights granted by this license or the NO-ANT or NO-CLOSEWEIGHT
       exclusions.

3.4 Independent Code. This Section 3 does not require licensing
   pre-existing code that is not Built Code and that is not derived from,
   linked to, or built using the Work. Mere aggregation of such independent
   code with Built Code does not make the independent code Built Code,
   provided that the independent code is not linked to, incorporated into,
   or used to build the Built Code. The Work and Built Code remain subject
   to Sections 2 and 3.

3.5 Further Propagation. Any work built using Built Code is itself Built
   Code and must be licensed under this license. The obligations in this
   Section 3 apply recursively to each generation of Built Code.

3.6 No Grant to Excluded Parties. Nothing in this Section 3 grants any
   license, permission, or right to an Excluded Party. Built Code remains
   subject to Section 2 regardless of whether a licensee characterizes it
   as a separate work or as a new work independent of the Work.

4. DISCLAIMER.
   THE WORK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
   OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
   MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
   IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
   CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
   TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE WORK
   OR THE USE OR OTHER DEALINGS IN THE WORK.
