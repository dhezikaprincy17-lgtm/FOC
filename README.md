# 🌊 AI Underwater Cable Repair Mission Coordinator

An AI-powered underwater cable repair mission coordination workflow built using **n8n, AI agents, and safety validation logic**.

This project simulates how an intelligent mission coordinator can analyze underwater cable fault alerts, collect marine telemetry, generate repair plans, evaluate operational risks, manage revision attempts, and request human approval before authorizing a mission.

## 📌 Project Overview

Submarine internet cables are essential for global communication. When an underwater cable develops a fault, repair operations require careful planning due to deep-water conditions, ocean currents, ROV limitations, and environmental restrictions.

This project introduces an AI-assisted mission coordination workflow that automates the decision-making process for a simulated underwater cable repair operation.

The workflow combines AI-based planning with rule-based safety checks and human supervision to ensure that mission decisions are not made solely by an AI model.

## 🎯 Objectives

- Automate underwater cable fault alert processing.
- Analyze fault location, depth, and water pressure.
- Simulate marine telemetry collection.
- Generate an AI-assisted ROV repair mission plan.
- Evaluate mission safety using an independent Safety Critic.
- Track mission revision attempts.
- Prevent operations in restricted marine areas.
- Require engineer approval for deep-water missions.
- Generate structured mission reports.
- Store mission history for future reference.

## ⚙️ Technologies Used

- **n8n** – Workflow automation and orchestration
- **Google Gemini** – AI-based mission planning and alert analysis
- **JavaScript** – Custom workflow logic using Code nodes
- **n8n IF Nodes** – Conditional routing and safety decisions
- **n8n Data Tables** – Mission history storage
- **AI Agent / LLM Workflow Components** – Intelligent mission planning

## 🏗️ Workflow Architecture

The project follows a structured mission coordination process.

1. **Manual Trigger** – Starts the workflow manually for testing and simulation.
2. **Edit Fields** – Provides the initial mission alert and environmental information.
3. **Guardrail IF Node** – Checks whether the fault location is inside a protected coral sanctuary or an active shipping lane.
4. **Live Marine Telemetry** – Simulates ocean current conditions, ROV battery status, tether condition, and support ship availability.
5. **AI Mission Planner** – Uses AI to propose a repair plan based on mission details and telemetry.
6. **Safety Critic** – Independently checks ocean current, ROV battery, and tether safety conditions.
7. **Revision Controller** – Tracks the number of safety revision attempts.
8. **Mission Decision** – Routes safe and unsafe mission plans through different workflow branches.
9. **Retry Decision** – Determines whether an unsafe plan can undergo another revision.
10. **Mission Correction** – Generates correction instructions for identified safety issues.
11. **Mission On Hold** – Stops the simulated mission if the maximum revision attempts are reached.
12. **Human Approval Check** – Identifies missions that require additional engineer approval based on mission depth.
13. **Engineer Approval Required** – Records a pending approval state for high-depth missions.
14. **Final Mission Report** – Generates a structured report containing mission details, safety results, and approval status.
15. **Save Mission History** – Stores mission report information in an n8n Data Table.

## 🔄 Workflow Logic

The workflow follows a safety-oriented decision process:

**Mission Alert → Guardrail → Telemetry → AI Planner → Safety Critic → Revision / Safety Decision → Human Approval → Mission Report → History Storage**

### Guardrail Validation

The workflow checks whether the reported fault location is restricted.

- Protected coral sanctuary: Mission aborted or held.
- Active shipping lane: Mission aborted or held.
- Valid location: Workflow continues to telemetry collection.

### AI Mission Planning

The AI Mission Planner generates a proposed mission plan containing:

- Selected ROV
- Descent path
- Repair window
- Risk level
- Descent angle
- Support ship position

### Safety Critic

The Safety Critic independently evaluates the proposed mission.

Example safety rules:

- Ocean current above 2 m/s: Unsafe
- ROV battery below 70%: Unsafe
- Tether condition not marked as good: Unsafe

The Safety Critic returns a structured decision:

- `SAFE`
- `UNSAFE`

### Mission Revision

When a mission is marked unsafe, the workflow can generate correction instructions and track revision attempts.

The intended revision policy is a maximum of three attempts. Missions that remain unsafe must be placed on hold rather than automatically authorized.

### Human Approval

Missions deeper than 1200 metres require additional engineer review in the simulation.

The workflow records an approval status such as:

- `PENDING`
- `APPROVED`
- `REJECTED`

A pending approval does not grant deployment permission.

## 🧪 Sample Mission Input

The following sample data can be used to test the workflow.

```json
{
  "mission_id": "MISSION001",
  "fault_location": "KM45",
  "depth": 1500,
  "water_pressure": 150,
  "coral_sanctuary": false,
  "shipping_lane": false,
  "ocean_current": 2.5,
  "rov_battery": 90,
  "tether_status": "good",
  "engineer_approval": "pending",
  "revision_count": 0
}
```

## 📊 Expected Workflow Results

Depending on the mission input, the workflow can produce outcomes such as:

| Scenario | Expected Result |
|---|---|
| Restricted coral sanctuary | ABORTED / ON HOLD |
| Active shipping lane | ABORTED / ON HOLD |
| Strong ocean current | UNSAFE |
| Low ROV battery | UNSAFE |
| Unsafe plan with revision attempts available | REVISION REQUIRED |
| Maximum revision attempts reached | ON HOLD |
| Deep-water mission | ENGINEER APPROVAL REQUIRED |
| Safe mission with required approval | Eligible for further authorization checks |

## 💾 Mission History

Mission reports are stored using an n8n Data Table named:

`Mission_History`

The report can include:

- Mission ID
- Fault location
- Fault depth
- Selected ROV
- Battery status
- Ocean current
- Safety decision
- Revision count
- Engineer approval status
- Mission status
- Deployment permission
- Report creation timestamp

This enables the workflow to retain a history of simulated mission decisions.

## 🚀 How to Run the Project

1. Open your n8n instance.
2. Import or recreate the workflow using the project's node configuration.
3. Configure the Google Gemini credentials for the AI planning node.
4. Configure the mission input fields in the Edit Fields node.
5. Ensure the IF branches and Code nodes are connected correctly.
6. Configure the `Mission_History` Data Table.
7. Click **Execute Workflow**.
8. Inspect the output of each node to follow the mission decision process.
9. Open the Data Table to view the stored mission reports.
10. Modify the sample input values to test different scenarios.

## 🔮 Future Enhancements

- Integration with real underwater sensor systems.
- Live ocean current and weather API integration.
- Real-time ROV battery and tether telemetry.
- Advanced AI agent planning with external tools.
- Persistent approval and workflow resume mechanism.
- Improved revision loop with automatic replanning and repeated safety validation.
- Mission history dashboard and visualization.
- Notification system for engineer approval requests.
- Integration with real marine robotics platforms in a controlled operational environment.

## ⚠️ Limitations and Safety Disclaimer

This project is an **educational workflow automation and simulation prototype**.

Marine telemetry, support ship information, and mission conditions are simulated. The workflow is not connected to real underwater cable infrastructure or live ROV equipment.

AI-generated plans and simulated safety checks must not be treated as real-world deployment authorization. Actual underwater repair operations require verified telemetry, qualified marine engineers, certified equipment, environmental compliance, and independent operational safety procedures.

## 👩‍💻 Project Purpose

This project demonstrates how AI, workflow automation, conditional logic, and human supervision can be combined to create an intelligent mission coordination system for complex underwater repair scenarios.

**Built with n8n and AI-assisted workflow automation.**

---

🌊 *AI-Assisted Planning. Safety-First Decisions. Human-Supervised Missions.*
