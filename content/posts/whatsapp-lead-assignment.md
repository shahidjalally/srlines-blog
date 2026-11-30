---
title: "Automated WhatsApp Lead Assignment and Inbox Routing"
description: "Assign WhatsApp chats to the right agent and give supervisors visibility into unanswered enquiries, bookings and handoffs."
date: 2026-11-30
draft: false
guide_schema: true
categories: ["WhatsApp Automation"]
---

Use a shared WhatsApp inbox with explicit queue, owner and reply status fields. A customer’s second message should reopen or update their existing conversation when appropriate, so one booking enquiry stays with one team.

## Set routing rules in order

1. Keep the current owner when there is an active assignment and the person is available.
2. Identify the queue from the enquiry type, location, language or booking reference. Route uncertain or unsupported messages to triage.
3. Choose an available agent. Use a defined fallback when the queue is closed or no agent is eligible.
4. Give supervisors an unassigned queue and an age threshold for escalation. Record each reassignment and the reason.
5. Send the appointment reminder from the booking record and attach any reply to the conversation with the same booking reference.

## Test visibility before choosing a platform

Send two chats from the same test number, then simulate a shift change, an absent agent, an unknown booking ID and a reminder reply. A supervisor should be able to see who owns each case, how long it has waited, and whether it was resolved. Ask vendors to demonstrate the workflow with the plan you are evaluating and export the assignment history for review.

See [appointment reminders]({{< relref "whatsapp-appointment-reminders.md" >}}) and the [SRLINES wCRM shared inbox](https://srlines.net/products/wcrm.html).

## Route chats by specialist expertise

Match each enquiry to a department and then a skill, such as an insurance renewal, workshop booking or a technical product line. Filter for agents with the needed language, authorization and availability. Keep repeat replies with their current owner when possible and escalate unanswered conversations to the queue supervisor. Test a scenario with no matching specialist so ownership remains visible.
