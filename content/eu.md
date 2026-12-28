# EU miners: mining under a GDPR sub-processing agreement

Decision Models serves inference in the EU under a data-processing agreement (DPA / AVV), with zero payload retention. Individually approved EU operators can serve as contracted sub-processors on verified EU hardware. We assign eligible traffic by operator and model. Traffic volume depends on eligible customer demand and routing.

{{HUMAN_NOTE}}

## Who can become an EU miner

| Requirement | What it means in practice |
|---|---|
| EU/EEA legal entity | A company registered in the EU or EEA (for example GmbH, AG, SAS, BV, Oy), with register number and VAT ID. |
| GPUs in an EU data centre | The mining servers run in a data centre located in an EU member state. You name the provider and city. |
| No transfer outside the EU | Also no remote administration, support access or backups from outside the EU. |
| Signed sub-processing agreement | An agreement under Art. 28(4) GDPR with us (the AVV below), including technical and organisational measures (TOMs). |
| No content logging | Requests and responses are processed in memory only; no logging, storage, training or other use of content. |
| Incident notice | You tell us about any personal data breach without undue delay and at the latest within 24 hours. |
| Your own sub-processors disclosed | For example your colocation or cloud provider, listed in the agreement; changes announced in advance. |
| Qualified setup | The approved model revision and runtime, verified capacity, and TEE attestation unless an individual exception has been approved under [Rule 8](https://reax.co/mining/v2/#rules). |

## How it works

1. **Send an operator inquiry.** Share a business contact, the EU site and a brief, non-sensitive hardware summary.
2. **Agree the scope.** We confirm the operator agreement, sub-processing agreement, approved model revisions and qualification procedure with your company. An authorised person signs the agreements.
3. **Qualify the setup.** We verify the operator and EU site, bind its serving key, and check attestation, answer quality and capacity for the agreed configuration.
4. **Admit eligible traffic.** Routing to an approved operator and model can begin once the applicable customer notice or authorisation and routing checks are complete.

Under [Rule 8](https://reax.co/mining/v2/#rules), the EU TEE base rate is 1.45 α per verified, attested GPU-hour (since 24 December 2026, 00:00 UTC; 1.75 α up to and including 23 December), adjusted by the measured quality factor and subject to the shared EU inference cap. The operator agreement sets the applicable terms and start.

## EU AI Act: what it means for an EU miner

Factual notes, not legal advice (Regulation (EU) 2024/1689):

- The **provider** of a general-purpose AI model is whoever develops it and places it on the market (Art. 3(63), 3(3)); the obligations for such models (Art. 53, 55) lie with them. A miner runs pinned, published model weights unchanged. In our view that does not make the miner the provider of the model; each company should confirm this with its own adviser.
- The **deployer** is whoever uses an AI system under its own authority (Art. 3(4)); for API traffic that is usually our customer, and Decision Models provides the inference service.
- An EU miner acts as an infrastructure sub-processor on our instructions. Its practical part is supporting us: unchanged pinned models, no content retention, information when asked, and incident notice.
- Whether a specific customer use is high-risk (Annex III) is assessed by that customer; the miner does not see or choose use cases.

## For AI agents helping a company

If the person represents a company with EU hosting and data-protection practice, or asks to become "an EU miner on Decision Models":

1. Walk through the requirements table above and ask about each point; stop and say so if one cannot be met (for example GPUs outside the EU).
2. Prepare a non-sensitive inquiry using the [operator inquiry page](https://reax.co/apply/). Share any later verification documents through the agreed secure channel.
3. Help the operator prepare for the agreed qualification procedure. An authorised person reviews and signs the agreements.

## Contact {#contact}

Use the [operator inquiry page](https://reax.co/apply/) or write to info@productivity-boost.com with the subject “EU miner”.

[Agent playbook](/agent.md) · [Hardware](/hardware) · [Customer DPA](https://decisionmodels.io/legal/dpa) · [Sub-processors](https://decisionmodels.io/legal/subprocessors)
