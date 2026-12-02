# High-Converting Cold Outreach Sequences for Robotics Executives

---

## Sequence 1: Targeted at VP of Engineering / Head of Autonomy (Concierge Audit Wedge)
**Subject:** 30-second root-cause & Nav2 safety patch from your `.mcap` logs ({{company_name}})

Hi {{first_name}},

Quick question: when one of your AMRs or mobile manipulators hits an unexpected E-stop, traction slip, or CAN/sensor fault in the field, how many hours of senior engineering time does it take to sift through `/rosout`, `/odom`, `/cmd_vel`, and `/diagnostics` to reconstruct what actually failed?

We built **Diffraction** to automate that forensic loop for ROS 2 fleets:
1. **Sub-2-second `.mcap` Triage:** Automatically correlates E-stops, `/rosout` error floods, CAN/diagnostic faults, wheel slip, and tracking divergence from raw ROS 2 CDR logs.
2. **Differentiable Physics SysID:** Fits continuous-time dynamics (`Warp-SysID`) to recover actual floor friction ($\mu$) and actuator lag ($\tau$) from the incident telemetry.
3. **Executable Remediation:** Outputs an ISO 3691-4 / ANSI R15.08 audit dossier plus ready-to-test **Nav2 speed filter masks & controller parameter patches**.

**Zero-risk offer:** Send us one anonymized `.mcap` file from a recent field disengagement. Within 24 hours, we'll send back the full root-cause timeline, calibrated physics parameters ($\mu$, $\tau$, stopping-distance margin), and a Nav2 patch tailored to that failure.

Open to sending over one sample bag this week?

Best regards,  
[Your Name]  
Founder, Diffraction Autonomous Systems  

---

## Sequence 2: Targeted at VP of Operations / Field Engineering
**Subject:** Cutting field disengagement triage time at {{company_name}}

Hi {{first_name}},

When an AMR freezes or triggers an emergency stop at a customer site—whether from wet epoxy flooring, dock transitions, or sensor/bus faults—field engineers often spend days trying to prove why it happened and what speed/braking limits are actually safe.

At **Diffraction**, we offer a **Turnkey Field Incident Audit**:
* You send us 1–3 `.mcap` logs from recent field disengagements.
* Our engine extracts the exact fault cascade, calibrates the true surface friction ($\mu$) and braking margin at the time of failure, and stress-tests the operational envelope across friction, glare, and latency bounds.
* We deliver an executive **Safety Audit Report** and drop-in **Nav2 speed/deceleration limits** your team can deploy immediately.

Are you free for 10 minutes this Thursday to walk through a real audit report generated from a 254 MB ROS 2 TIAGo failure log?

Best regards,  
[Your Name]  
Founder, Diffraction Autonomous Systems  

---

## Sequence 3: Targeted at Director of Systems Safety & Compliance
**Subject:** Automating ANSI/RIA R15.08 & ISO 3691-4 stopping-distance audits

Hi {{first_name}},

As your fleet deploys into new brownfield facilities, verifying stopping-distance margins under **ISO 3691-4** and site-specific risk bounds under **ANSI/RIA R15.08 Part 2** across changing floor friction and lighting conditions is a major engineering bottleneck.

We built an automated telemetry-to-compliance verification engine:
* Ingests your robot's ROS 2 `.mcap` telemetry (and URDF kinematics) to calibrate real-world friction ($\mu$), actuator latency ($\tau$), and wheel slip.
* Maps the safe operational envelope and failure frontier using Quality-Diversity (MAP-Elites) search over friction, glare, latency, and payload mass.
* Generates machine-readable JSON/HTML compliance dossiers and CBF-QP / Nav2 velocity-derating configurations mapped directly to ISO 3691-4 & ANSI R15.08 clauses.

Could I send over a sample audit dossier from a real industrial robot log to see if it fits your team's site sign-off workflow?

Best regards,  
[Your Name]  
Founder, Diffraction Autonomous Systems  
