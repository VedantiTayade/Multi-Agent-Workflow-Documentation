# Multi-Agent Workflow Documentation
## Multi-SLM Collaborative Intelligence – Healthcare Assistant

**Project Group:** Group 10  
**Documentation Contributor:** Vedanti Tayade

---

## 1. Introduction

The Multi-SLM Healthcare Assistant is an AI-based system designed to provide preliminary diagnosis support, medical report analysis, response verification, and failure recovery.

The system uses multiple Small Language Models (SLMs), with different agents responsible for specialized tasks. A Coordinator Agent manages the workflow and distributes patient requests to the appropriate agents.

The purpose of this multi-agent architecture is to improve response reliability through specialized processing, verification, and recovery mechanisms.

The system is designed to support healthcare information and clinical decision-making, not replace qualified healthcare professionals.

## 2. Proposed System Architecture

The proposed architecture consists of the following components:

1. Patient Input
2. Coordinator Agent
3. Diagnosis Agent
4. Report Analysis Agent
5. Treatment Support Agent
6. Verification Agent
7. Failure Recovery Agent
8. Consensus and Confidence Fusion
9. Final Response Generation

### 2.1 Patient Input

The patient provides information such as:
- Symptoms and their duration.
- Relevant medical history.
- Medical report text.
- Additional health-related concerns.

The input is passed to the Coordinator Agent for processing.

### 2.2 Coordinator Agent

The Coordinator Agent is the central controller of the system.

Responsibilities:
- Receive patient input.
- Identify the request type.
- Structure the input.
- Decide which agents are required.
- Distribute tasks to the relevant agents.
- Collect agent responses.
- Send the responses for verification.
- Manage recovery and retry operations.
- Combine verified results into a final response.

### 2.3 Diagnosis Agent

The Diagnosis Agent analyzes patient symptoms using an SLM.

**Input:**
- Patient symptoms.
- Symptom duration.
- Relevant patient context.

**Responsibilities:**
- Analyze the provided symptoms.
- Generate possible health explanations.
- Identify warning signs where possible.
- Return an experimental preliminary assessment.

**Output:**
- Generated health information.
- Agent status.
- Input symptoms.
- Safety warning.

The output is not a confirmed medical diagnosis.

### 2.4 Report Analysis Agent

The Report Analysis Agent interprets medical report text.

**Input:**
- Extracted medical report text.
- Relevant patient context.

**Responsibilities:**
- Summarize medical report information.
- Explain medical terminology.
- Identify relevant report findings.
- Highlight information that may require professional review.

**Output:**
- Generated report summary.
- Report findings.
- Agent status.
- Safety warning.

### 2.5 Treatment Support Agent

The Treatment Support Agent provides general educational healthcare information.

**Input:**
- Patient concern.
- Relevant symptoms and findings.
- Relevant medical context.

**Responsibilities:**
- Generate general healthcare information.
- Explain precautions.
- Encourage consultation with healthcare professionals when necessary.

The agent must not independently diagnose, prescribe medication, or recommend specific treatment.

**Output:**
- General healthcare information.
- Precautions.
- Professional consultation reminder.

### 2.6 Verification Agent

The Verification Agent checks the generated response before it is returned to the patient.

**Input:**
- Original patient input.
- Generated response.
- Relevant outputs from specialist agents in the proposed architecture.

**Responsibilities:**
- Check whether the response is empty or incomplete.
- Detect repeated input.
- Identify potentially unsafe medical instructions.
- Check consistency between agent outputs.
- Flag unsupported or conflicting information.
- Determine whether additional review is necessary.

The existing implementation performs basic response-length, repetition, and unsafe-keyword checks. Advanced medical fact-checking and RAG-based verification are proposed enhancements.

### 2.7 Failure Recovery Agent

The Failure Recovery Agent is part of the proposed architecture.

**Input:**
- Failed agent response.
- Uncertain output.
- Conflicting agent responses.
- Error details.

**Responsibilities:**
- Identify agent failures.
- Request a retry when appropriate.
- Route the task to an alternate SLM when available.
- Send unresolved cases for clinician review.

The recovery mechanism should have a limited retry count to prevent repeated failures.

### 2.8 Consensus and Confidence Fusion

The Coordinator collects verified agent outputs and combines relevant information.

The system should:
- Consider the findings of different agents.
- Identify disagreements.
- Consider verification results.
- Preserve uncertainty.
- Generate an appropriately qualified confidence score.

Confidence scores must be validated and should not be treated as guaranteed medical probabilities.

---

## 3. Existing System Workflow

The current implementation follows a request-based routing approach.

1. Patient submits a request.
2. Coordinator receives the request type and input.
3. Coordinator selects one specialist agent.
4. The selected agent generates a response.
5. Verification Agent checks the response.
6. Coordinator returns the result.

Supported request types in the current Coordinator:
- symptoms
- report
- treatment

The current Coordinator does not yet execute all specialist agents in parallel.

## 4. Proposed End-to-End Workflow

The proposed workflow is:

1. Patient submits symptoms and/or medical report information.
2. Coordinator validates and structures the input.
3. Coordinator identifies the relevant tasks.
4. Diagnosis Agent analyzes symptoms.
5. Report Analysis Agent analyzes medical report text when supplied.
6. Treatment Support Agent provides general educational information when relevant.
7. Coordinator collects the specialist outputs.
8. Verification Agent checks the outputs for safety and consistency.
9. If outputs are uncertain or conflicting, Failure Recovery Agent handles retry or escalation.
10. Verified outputs are combined.
11. The final response is returned to the patient with appropriate uncertainty information.

## 5. Agent Communication Protocol

All agents should follow a common communication structure.

Each message should contain:

- request_id
- agent_name
- task
- input
- output
- status
- confidence
- uncertain
- error
- timestamp

### Example JSON Message

```json
{
  "request_id": "REQ001",
  "agent_name": "diagnosis_agent",
  "task": "analyze_symptoms",
  "input": {
    "symptoms": "Fever and headache",
    "duration": "3 days"
  },
  "output": {
    "generated_response": "Possible health explanations..."
  },
  "status": "completed",
  "confidence": null,
  "uncertain": true,
  "error": null,
  "timestamp": "2026-12-02T10:30:00"
}
```

### Status Values

| Status | Meaning |
|---|---|
| pending | Task is waiting for execution |
| completed | Agent successfully completed its task |
| failed | Agent could not complete its task |
| needs_review | Additional checking is required |

The confidence field should remain null when a meaningful confidence estimate is unavailable.

## 6. Input and Output Summary

| Component | Input | Output |
|---|---|---|
| Coordinator | Patient request | Task assignments and combined response |
| Diagnosis Agent | Symptoms | Preliminary health information |
| Report Analysis Agent | Report text | Report summary and findings |
| Treatment Support Agent | Patient concern and relevant context | General healthcare information |
| Verification Agent | Original input and agent responses | Verification decision and issues |
| Failure Recovery Agent | Failed or uncertain outputs | Retry or escalation result |

## 7. Error and Uncertainty Handling

The system should handle the following situations:

### 7.1 Agent Failure

If an agent fails:
- Record the error.
- Retry the task once.
- If the retry fails, mark the agent as unavailable.
- Route the unresolved task for clinician review where necessary.

### 7.2 Uncertain Response

If an agent cannot generate a reliable answer:
- Mark the response as uncertain.
- Preserve the uncertainty information.
- Request additional patient information if needed.
- Escalate unresolved cases for professional review.

### 7.3 Conflicting Responses

If two agents produce conflicting information:
- Send both outputs to the Verification Agent.
- Identify the conflicting findings.
- Request further verification or recovery.
- Avoid presenting an unsupported conclusion as certain.

### 7.4 Verification Failure

If the Verification Agent rejects a response:
- Do not automatically approve the response.
- Request correction or additional verification.
- Escalate unresolved safety concerns.

### 7.5 Emergency Warning Signs

If potential emergency symptoms are identified, the system should prioritize urgent medical assessment rather than waiting for normal agent processing.

## 8. Safety and Privacy Considerations

- Patient information should be handled securely.
- Patient identifiers should be minimized or pseudonymized.
- Agents should only receive information required for their tasks.
- Medical outputs should clearly indicate their experimental nature.
- The system should not independently prescribe medication.
- Uncertain or unsafe outputs must not be presented as confirmed diagnoses.
- Clinician review should remain available for unresolved cases.

## 9. Current Implementation and Proposed Improvements

| Feature | Current Status |
|---|---|
| Coordinator routing | Implemented |
| Diagnosis Agent | Implemented |
| Report Analysis Agent | Implemented |
| Treatment Support Agent | Implemented |
| Basic response verification | Implemented |
| Parallel specialist execution | Proposed |
| Standard JSON communication | Proposed |
| Failure Recovery Agent | Proposed architecture |
| Alternate SLM retry | Proposed |
| RAG-based verification | Proposed |
| Consensus and confidence fusion | Proposed |

## 10. Conclusion

The Multi-SLM Healthcare Assistant uses specialized agents to divide healthcare-related tasks into smaller responsibilities.

The Coordinator manages the workflow, specialist agents generate relevant information, and the Verification Agent checks the generated responses.

The proposed Failure Recovery Agent, consensus mechanism, and confidence fusion process aim to improve the reliability of the overall system.

This collaborative architecture provides a foundation for an experimental healthcare assistant that supports, but does not replace, qualified medical professionals.
