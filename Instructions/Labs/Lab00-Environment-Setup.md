---
lab:
    title: 'Set up your lab environment'
    description: 'Verify your Power Platform access and environment before starting the course labs'
    duration: '20 minutes'
    level: 100
    islab: true
---

# Set up your lab environment

In this exercise, you verify that your Power Platform access and environment are ready for the hands-on labs in this course.

This exercise should take approximately **20** minutes to complete.

## About Contoso Field Services

Throughout this course, all labs follow a single, connected scenario based on a fictional company called **Contoso Field Services**.

Contoso Field Services installs and repairs industrial equipment for business customers across the region. When a customer's equipment fails — a conveyor belt stops mid-shift, a hydraulic press loses pressure, a cooling system goes offline — they need help fast.

Today, Contoso's process is entirely manual:

- Customers call or email to report issues
- Agents record requests in spreadsheets
- Managers assign technicians by phone
- Technicians receive job details verbally or by text
- Customers have no way to check their request status without calling back

Over the course of these labs, you'll build a complete Power Platform solution that transforms this process. By the end of Day 3, Contoso will have:

- A **Dataverse data model** to store and manage Work Orders
- A **canvas app** for field technicians to view and update their jobs on mobile
- A **model-driven app** for service managers to track and prioritize all open requests
- A **customer portal** built with Power Pages where customers can submit requests and check status online
- **Automated flows** that notify technicians when they're assigned and route critical requests through a manager approval
- An **AI-powered assistant** that lets agents query Contoso's service history in natural language

Every table, app, flow, and automation you build will be part of this single solution — so what you create in one lab is used in the next.

## Before you start

Your Authorized Lab Host (ALH) or instructor must provide:

- A work account in the format `username@domain.onmicrosoft.com` and the appropriate Power Apps, Power Automate, Power Pages, and Copilot Studio licenses or eligible trials for the labs. A Microsoft 365 license alone isn't sufficient.
- A dedicated [**sandbox environment**](https://learn.microsoft.com/en-us/power-platform/admin/sandbox-environments) for your lab work, with a Microsoft Dataverse database and a name provided to you. You need access to the environment, including permissions to create apps, flows, sites, and security roles in the Power Platform admin center.
- Eligible capacity for the AI Builder prompts, Copilot Credits for the Copilot Studio agent, and access to the required Copilot features in the environment.

Use the same account and training environment throughout the course. Ask your instructor to resolve missing licenses, permissions, capacity, or features before continuing.

> [!NOTE]
> Don't use a personal Microsoft account or an unmanaged developer environment for these labs. Microsoft is retiring the Power Apps Developer Plan and unmanaged developer environments. Existing unmanaged developer environments are marked as suspended starting December 15, 2026, and deleted starting January 15, 2027. See [Microsoft's deprecation guidance](https://learn.microsoft.com/en-us/power-platform/important-changes-coming#deprecation-of-unmanaged-developer-environments-and-the-power-apps-developer-plan). If you have existing work in Dev One, ask your administrator to follow that guidance to preserve or migrate it before continuing in the supported environment.

## Task 1: Sign in to Power Apps and select your environment

1. Open a browser and go to [**Power Apps**](https://make.powerapps.com) at `https://make.powerapps.com`.

1. Sign in using the Microsoft 365 credentials provided by your Authorized Lab Host.

1. If prompted to stay signed in, select **Yes**.

1. If prompted, select **Get Started** and keep the default country or region settings.

1. If prompted to start a Power Apps trial, follow the prompts if directed by your instructor.

1. Select the environment picker in the upper-right corner, and then select the sandbox environment provided by your ALH or instructor. Note its name; this is your **training environment** for all the labs.

> [!NOTE]
> Your training environment must include Microsoft Dataverse. If you don't see it in the environment list or can't access Dataverse, ask your instructor for help.

## Task 2: Verify your Power Automate access

1. Open a new browser tab and go to [**Power Automate**](https://make.powerautomate.com) at `https://make.powerautomate.com`.

1. Sign in with the same Microsoft 365 credentials.

1. Confirm you are in your training environment (check the environment picker in the top-right). If it shows a different environment, switch to your training environment.

1. In the left navigation, select **+ Create**. Confirm you can see **Automated cloud flow** as an option.

> [!NOTE]
> Labs 8 and 9 use the Dataverse connector in Power Automate, which is a premium connector. If you see a licensing or permissions message when building flows, ask your instructor for help.

## Task 3: Verify your Power Pages access

Power Pages is a separate product from Power Apps. You will need Power Pages access for Lab 7 (Day 3).

1. Open a new browser tab and go to [**Power Pages**](https://make.powerpages.microsoft.com) at `https://make.powerpages.microsoft.com`.

1. Sign in with the same Microsoft 365 credentials.

1. If prompted to start a trial, select **Get started** and follow the prompts if directed by your instructor.

1. Select the same training environment in the environment picker.

1. Confirm that the **Create a site** page loads and displays options to create a new site.

> [!NOTE]
> You don't need to create a site now. You'll build the Contoso customer portal in Lab 7.

## Task 4: Verify AI Builder access

AI Builder is used in Lab 10 to create a grounded prompt that queries Contoso's service history. The environment needs eligible AI capacity to run the prompt.

1. Return to [**Power Apps**](https://make.powerapps.com) at `https://make.powerapps.com` and confirm you are in your training environment.

1. In the left navigation, select **AI hub**.

1. Confirm that the AI hub loads and you can see options for **Prompts**, **AIModels**, and other AI Builder features.

1. If you see a message about capacity or a prompt to start a trial, ask your instructor to confirm that eligible capacity is available.

> [!NOTE]
> AI capacity is consumed when a prompt is run or a model is used. Use the **Test** feature thoughtfully during Lab 10 to avoid depleting the available capacity before completing the exercise.

## You're ready

Once you've completed all four tasks, you are ready to begin Lab 1. Keep your browser open with Power Apps and Power Automate tabs active — you'll use them throughout the course.

Your instructor will confirm that everyone's environment is set up before the first lab begins.
