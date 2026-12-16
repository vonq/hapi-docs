---
id: screening-jobs-and-applications
title: Screening-Jobs & Applications
description: Create screening jobs, submit applications, manage candidates, download dossier PDFs.
category: guides/screening
endpoints:
- POST /v3/screening/jobs/
- GET /v3/screening/jobs/
- GET /v3/screening/jobs/{id}/
- PATCH /v3/screening/jobs/{id}/requirements/
- POST /v3/screening/jobs/{id}/requirements/
- DELETE /v3/screening/jobs/{id}/requirements/{requirement_id}/
- PATCH /v3/screening/jobs/{id}/interview-questions/
- POST /v3/screening/jobs/{id}/interview-questions/
- DELETE /v3/screening/jobs/{id}/interview-questions/{question_id}/
- PATCH /v3/screening/jobs/{id}/settings/
- DELETE /v3/screening/jobs/{id}/
- POST /v3/screening/jobs/{job_id}/applications/
- GET /v3/screening/jobs/{job_id}/applications/
- GET /v3/screening/jobs/{job_id}/applications/{id}/
- DELETE /v3/screening/jobs/{job_id}/applications/{id}/
- GET /v3/screening/jobs/{job_id}/applications/{id}/attachments/
- GET /v3/screening/jobs/{job_id}/applications/{id}/attachments/{file_type}/
prerequisites:
- screening-introduction
related:
- screening-introduction
- screening-webhooks
audience:
- developer
difficulty: intermediate
keywords:
- screening_job
- application
- interview_question
- dossier
- finalization_time_hours
- knockout_difficulty
- interview_difficulty
- application_status
---

# Jobs & Applications

> Create screening jobs, submit candidate applications, and retrieve AI-enriched dossiers.

## Overview

A **screening job** defines what you are hiring for-the title, description and company info, from which the AI writes the criteria candidates are evaluated against. The job's own content is fixed once created: you cannot change the title, description or company, only soft-delete the job. Its requirements and interview questions _can_ be edited, added to and removed once the AI has finished preparing them, and from then on its knockout and interview difficulty can be changed too.

An **application** represents a single candidate screening session tied to a job. You submit the candidate's contact details and resume, the candidate completes the screening flow, and HAPI returns an enriched dossier with scores and parsed data.

For background on how screening fits into HAPI, see [Screening-Introduction](./01-introduction.md).

## Key Concepts

- **Requirements**-criteria the AI uses to evaluate candidates. Candidates can be asked a requirement's `question`, as written or rephrased by the AI. Each requirement has a `summary`, a `question` and an optional `description`.
- **Screening requirements**-shortly after job creation, the AI writes the requirement set from the job description. A job therefore starts with none, and you cannot supply them when creating it. Once ready, `requirements_ready_at` is set and the job's `requirements` list holds the final version. [Job event webhooks](./webhooks.md#job-events) can notify you when this happens.
- **Editing questions**-once `requirements_ready_at` is set, you can reword the requirements and interview questions to be more specific, stricter, or to fix a typo. `PATCH` the entries you are changing, each with its `id`; omitted entries and omitted fields are left untouched. Only applications created after the change are assessed against the updated wording-candidates who already went through screening are not re-assessed.
- **Adding and removing questions**-`POST` to the same collection to add one requirement or interview question, and `DELETE` the entry to remove it. What you add is used exactly as written: the AI does not rewrite it, generate an interview question for it, or send another `ai_requirements_ready` webhook. Deleting a requirement also deletes the interview questions assessing it.
- **Interview questions**-the questions the AI interview agent asks during the screening conversation. They are generated from your requirements and become available on the job at the same time as the final `requirements`, in the job's `interview_questions` list. Each question assesses one requirement, and a requirement holds at most one question. Jobs with the interview agent disabled return an empty list.
- **Difficulty**-two settings decide how tough the screening is. `knockout_difficulty` caps the knockout questions the AI asks each candidate about what their resume leaves open: `quick` (up to 1, the default), `medium` (up to 3) or `comprehensive` (up to 5); a question the resume already answers is skipped. `interview_difficulty` picks which of the AI's interview question sets the interview agent asks: `EASY` (1 question), `MEDIUM` (up to 3, the default) or `HARD` (up to 5). The AI writes a set for every difficulty, so `interview_questions` always lists the set for the job's current `interview_difficulty`. Set both in `settings` when creating the job, and change them with `PATCH /v3/screening/jobs/{id}/settings/` once `requirements_ready_at` is set. A change applies to applications evaluated or interviewed after it. Each difficulty keeps its own interview questions, so edits made to one set stay with it and come back when you switch back to that difficulty. Some jobs report no `knockout_difficulty`; you can still set one.
- **Finalization**-the point at which screening completes and the dossier becomes available. Controlled by `finalization_time_hours` (default: 168 hours / 7 days).
- **Dossier**-the enriched candidate profile available after finalization. Includes `screened_payload` (same shape as `initial_payload`, enriched) and `screened_files`.
- **Attachments**-optional files submitted with an application (e.g. resume, cover letter). Accepted extensions: `.pdf`, `.docx`, `.jpg`, `.jpeg`, `.png`, `.txt`. Upload directly via `multipart/form-data` (`files`) or reference remote URLs via JSON (`remote_files`, 10 MB / 10-second download limit). Every entry in `initial_payload.attachments` must correspond to an uploaded or remote file, and vice versa.
- **ATS-collected pattern**-your ATS collects candidate data and submits it via the API. The candidate receives an `application_url` to complete screening.
- **HAPI-collected pattern**-you share the `job_screening_url` and candidates apply directly. These applications have `is_external_application: true`.

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `POST /v3/screening/jobs/` | Create a screening job with title, description, company info, and settings |
| `GET /v3/screening/jobs/` | List screening jobs (paginated), filterable by `status` and `requirements_ready` |
| `GET /v3/screening/jobs/{id}/` | Retrieve full job details including `data`, `requirements`, `interview_questions`, and `settings` |
| `PATCH /v3/screening/jobs/{id}/requirements/` | Edit the wording of the job's requirements |
| `POST /v3/screening/jobs/{id}/requirements/` | Add one requirement to the job |
| `DELETE /v3/screening/jobs/{id}/requirements/{requirement_id}/` | Delete one requirement and the interview questions assessing it |
| `PATCH /v3/screening/jobs/{id}/interview-questions/` | Edit the wording of the job's interview questions |
| `POST /v3/screening/jobs/{id}/interview-questions/` | Add one interview question, assessing one requirement |
| `DELETE /v3/screening/jobs/{id}/interview-questions/{question_id}/` | Delete one interview question |
| `PATCH /v3/screening/jobs/{id}/settings/` | Change the job's knockout and interview difficulty |
| `DELETE /v3/screening/jobs/{id}/` | Soft-delete a screening job |
| `POST /v3/screening/jobs/{job_id}/applications/` | Create a candidate screening application (supports multipart upload or remote file URLs) |
| `GET /v3/screening/jobs/{job_id}/applications/` | List applications with filtering by `status`, `screened_stage`, `is_external_application`, and sorting |
| `GET /v3/screening/jobs/{job_id}/applications/{id}/` | Retrieve full application details including `screened_payload` and `screened_score` |
| `DELETE /v3/screening/jobs/{job_id}/applications/{id}/` | Soft-delete an application |
| `GET /v3/screening/jobs/{job_id}/applications/{id}/attachments/` | List initial and screened files with authenticated and signed download URLs |
| `GET /v3/screening/jobs/{job_id}/applications/{id}/attachments/{file_type}/?filename=<name>` | Download a specific attachment file (`initial` or `screened`), for example `?filename=resume.pdf` |

See [Screening-Jobs & Applications - Endpoint Reference](./jobs-and-applications.endpoints.md) for full request/response details, body parameters, response field tables, and code examples.

## Workflows

### ATS-Collected Pattern

Your ATS collects the candidate's data and resume, then submits everything to HAPI. The candidate receives a link to complete the screening flow.

```mermaid
%%{init: {'sequence': {'useMaxWidth': true}}}%%
sequenceDiagram
    participant ATS
    participant HAPI
    participant Candidate

    ATS->>HAPI: POST /v3/screening/jobs/ (create job)
    HAPI-->>ATS: job id

    ATS->>HAPI: POST /v3/screening/jobs/{job_id}/applications/ (candidate data + resume)
    HAPI-->>ATS: application id + application_url

    ATS->>Candidate: Share application_url
    Candidate->>HAPI: Complete screening flow

    alt Polling
        ATS->>HAPI: GET /v3/screening/jobs/{job_id}/applications/{id}/
        HAPI-->>ATS: status: screened_success
    else Webhook
        HAPI-->>ATS: Webhook notification
    end

    ATS->>HAPI: GET /v3/screening/jobs/{job_id}/applications/{id}/attachments/
    HAPI-->>ATS: Dossier files (screened_files)
```

### HAPI-Collected Pattern

You share the job's public screening URL. Candidates apply directly-no application creation via the API is needed.

```mermaid
%%{init: {'sequence': {'useMaxWidth': true}}}%%
sequenceDiagram
    participant ATS
    participant HAPI
    participant Candidate

    ATS->>HAPI: POST /v3/screening/jobs/ (create job)
    HAPI-->>ATS: job id + job_screening_url

    ATS->>Candidate: Share job_screening_url (career page, email, etc.)
    Candidate->>HAPI: Apply + complete screening flow

    alt Polling
        ATS->>HAPI: GET /v3/screening/jobs/{job_id}/applications/?is_external_application=true
        HAPI-->>ATS: New applications with status updates
    else Webhook
        HAPI-->>ATS: Webhook notification
    end

    ATS->>HAPI: GET /v3/screening/jobs/{job_id}/applications/{id}/attachments/
    HAPI-->>ATS: Dossier files (screened_files)
```

## Edge Cases & Gotchas

<!-- theme: warning -->
> ### Phone Number Validation
> Phone numbers must include a country code (e.g. `+31612345678`) unless `skip_phone_validation` is enabled on the job. The default is `true` (validation skipped), but if set to `false`, missing country codes cause a `400` error.

<!-- theme: warning -->
> ### File and Attachment Matching
> Every filename listed in `initial_payload.attachments` must have a corresponding file in `files` (multipart) or `remote_files` (JSON), and every uploaded/remote file must be listed in `attachments`. A mismatch in either direction returns `400`.

<!-- theme: warning -->
> ### Remote File Limits
> Remote files have a 10-second download timeout and a 10 MB size limit. If the remote server is slow or the file is too large, the request fails.

<!-- theme: warning -->
> ### Duplicate Applications
> When `allow_duplicate_applies` is `false` on a job, the same candidate (same CV) cannot apply a second time through the job's public screening URL (`job_screening_url`). Applications your ATS sends through `POST /v3/screening/jobs/{job_id}/applications/` are not deduplicated, so your ATS is responsible for preventing those. The default is `false`; set it to `true` when creating the job to accept repeat applications through the screening URL.

<!-- theme: warning -->
> ### Partial Results on Timeout
> A `screened_timeout` application can still carry `screened_score`, `screened_payload` and `screened_files`, including a dossier. They reflect only what was collected before the deadline, usually the resume, so do not rank them alongside candidates who completed screening. Do not assume they are present, either: an application can time out with no score or dossier at all.

<!-- theme: warning -->
> ### Deleted Jobs
> Creating an application on a deleted job fails. Always check job `status` before submitting applications if your workflow allows job deletion.

<!-- theme: warning -->
> ### Data Retention
> Candidate data is removed 90 days after the screening job's campaign is closed (deleted through the API, or ended in the screening platform). After that, application payloads and notes come back empty, the attachment list is empty, and attachment downloads return `410 Gone`. Scores, stage, status and timestamps are kept. Retrieve and store anything you need in your ATS before the window closes; reopening a campaign suspends the countdown.

## Related

- [Screening-Introduction](./01-introduction.md)-overview and key concepts
- [Screening-Webhooks](./webhooks.md)-real-time notifications for screening events
- [Authentication](../03-authentication-and-users/authentication.md)-token and JWT authentication details
