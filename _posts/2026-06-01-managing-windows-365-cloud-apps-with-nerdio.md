---
title: 'Managing Windows 365 Cloud Apps with Nerdio Manager for Enterprise'
date: '2026-06-01'
status: draft
seo_title: 'Windows 365 Cloud Apps with Nerdio: Setup and Management'
meta_description: 'Manage Windows 365 Flex Cloud Apps through Nerdio Manager for Enterprise. Stream individual apps from shared Cloud PCs without provisioning a full desktop per user.'
focus_keyphrase: 'Windows 365 Cloud Apps Nerdio'
categories:
- Microsoft
- Technology
tags:
- Nerdio
- NME
- Windows 365
- Windows 365 Flex
- Cloud Apps
- Intune
- Automation
---

## Introduction

> **Heads up on naming:** Microsoft has renamed **Windows 365 Frontline** to **Windows 365 Flex**. This post uses the new **Flex** name throughout. The rebrand is still rolling out, so the Microsoft Intune admin center and some Nerdio Manager screens may still display "Frontline" in places, it refers to the same product and licenses.

*A quick scheduling note: this post is landing a month later than usual. May 1st, my normal publishing day, fell on a public holiday, so the Cloud Apps walkthrough moves to June instead.*

[Windows 365 Cloud Apps](https://learn.microsoft.com/en-us/windows-365/enterprise/cloud-apps) let users stream individual applications from a [Windows 365 Flex Cloud PC in Shared mode](https://learn.microsoft.com/en-us/windows-365/enterprise/introduction-windows-365-flex#windows-365-flex-in-shared-mode) without ever opening a full desktop session. Instead of giving every user their own Cloud PC, you publish specific applications that users launch from the [Windows App](https://learn.microsoft.com/en-us/windows-app/overview) as if they were installed locally. The compute runs on a Flex Shared mode Cloud PC in the background.

This is useful when users only need a handful of specific applications. Think of a customer-facing worker who needs access to a single line-of-business app for short sessions, or an external contractor who only needs one tool to complete a task.

[Nerdio Manager for Enterprise](https://getnerdio.com/) (NME) adds a management layer on top of this, so the same admin who provisions your Cloud PCs can stand up Cloud Apps from the same UI. In this post we will walk through what Cloud Apps are, how they differ from a full Cloud PC desktop experience, and how to manage them through NME.

> **Important:** Cloud Apps are a Flex Shared mode feature. They require Windows 365 Flex licenses, and they are not delivered from a user's dedicated Windows 365 Enterprise Cloud PC.

> **Note:** Windows 365 Cloud Apps support in Nerdio Manager is currently in Public Preview. Feature scope and UI may evolve in upcoming releases.

## What Are Windows 365 Cloud Apps?

A Cloud App is an individual application delivered from a Flex Shared mode Cloud PC to the user's local device through the [Windows App](https://learn.microsoft.com/en-us/windows-app/overview) client. Only the application window is displayed locally, not the full desktop. To the end user, a Cloud App appears in the Windows App as a standalone connection.

Because Flex Shared mode is non-persistent, every session starts on a fresh Cloud PC from a shared pool. When the user signs out, the Cloud PC is reset for the next user, and any data left behind is wiped. If you need user-specific app data and Windows settings to survive between sessions, enable [User Experience Sync (UES)](https://learn.microsoft.com/en-us/windows-365/enterprise/introduction-windows-365-flex#windows-365-flex-in-shared-mode) on the provisioning policy. 

One subtlety worth flagging: a published Cloud App can launch other apps that are installed on the same Cloud PC.

The licensing model is simple: the maximum number of concurrent sessions for a provisioning policy equals the number of Flex licenses you assign to that policy. Users who try to connect beyond that limit are denied with an error message until a session frees up. Flex Shared mode has no concurrency buffer, unlike Flex Dedicated mode.

## Prerequisites

This post assumes NME is already managing your Windows 365 estate, so the heavy lifting is done.

What is specific to Cloud Apps:

* **Windows 365 Flex licenses**, enough to cover concurrent users.
* **A way to get your apps onto the Cloud PC**: either an image that already contains them (a Managed Image created in NME under *Desktop Images*, a Microsoft Gallery Image, or a custom image uploaded directly), or an Autopilot Device Preparation policy that installs them via Intune during provisioning.
* **Windows App** installed on the user's local device.
* **NME role** with at least **Full access** to the **Intune > Windows 365** module. The built-in **Admin** role works; otherwise create a custom role.

<!-- TODO: Screenshot - prerequisites. Capture in NME at Settings > Integrations > Intune, showing Windows 365 set to "Manage" (under the Configurable Features / Delegated User Features heading). Optional second shot: the NME RBAC role config showing a role with Full access to the Intune > Windows 365 module. Frame the Manage toggle / Full-access setting; redact tenant name. -->

## Configuring Cloud Apps in NME

### Step 1: Get the apps onto the Cloud PC

Cloud Apps are discovered by scanning the provisioned Cloud PC, so the apps you want to publish need to be present there before discovery runs. You do not have to bake everything into the image to make that happen. There are two ways to land apps on the Cloud PC, and you can use either one or combine them:

* **Pre-install them in the image.** Use a custom image (or a Microsoft Gallery Image) that already contains the apps, and select it in the provisioning policy.
* **Deploy them with Intune via an [Autopilot Device Preparation policy](https://learn.microsoft.com/en-us/windows-365/enterprise/autopilot-device-preparation).

The Autopilot route is usually the more maintainable of the two, because you manage the app set as ordinary Intune apps instead of rebuilding and re-uploading an image every time the list changes. 

If you go with a custom image, make sure it is a [supported image](https://learn.microsoft.com/en-us/windows-365/enterprise/add-device-images) and that no tenant security policy blocks the PowerShell script Windows 365 uses to scan the Start Menu. Otherwise app discovery will silently fail. 

<!-- TODO: Screenshot - app source. For the image route, capture in NME at Desktop Images (the Managed/Gallery/custom image that holds the apps) and/or the "Cloud PC image" dropdown in the provisioning policy wizard, with the in-policy image preview showing the discovered Start Menu apps (note APPX/MSIX apps won't appear here yet). For the Autopilot route, capture the Autopilot Device Preparation policy attached on the provisioning policy's Configuration step. -->

### Step 2: Create a Cloud Apps provisioning policy

In NME, Cloud Apps use a dedicated provisioning policy, which is what Microsoft Intune calls "Access only apps".

1. Navigate to **Endpoints > Windows 365 > Provisioning Policies** and select **+ New policy**.
2. Enter a name and description.
3. In the **License type** dropdown, select **Frontline** (Nerdio Manager may still label this **Frontline** rather than **Flex**; it is the same SKU), and in the dropdown directly below, select **Shared Mode**.
4. In the **Experience** dropdown, select **Cloud App**.
5. In the **Cloud PC image** dropdown, select your prepared image.
6. Pick the language, region, and network connection. Flex Shared mode requires a single specific region, so this choice matters.
7. Under **Manual Entra ID group assignments**, for each Entra ID group select the group, choose a Cloud PC size, name the assignment, and enter the number of Cloud PCs to assign. That number drives concurrent session capacity for the group.
8. Select **Save**.

After saving, the policy is created and Flex Cloud PCs in Shared mode begin provisioning. Nerdio explicitly notes that the available Cloud Apps list "will populate after a short interval", so an empty list immediately after creating the policy is normal.

You can attach an [Autopilot Device Preparation policy](https://learn.microsoft.com/en-us/windows-365/enterprise/autopilot-device-preparation). Additionally, you can enable **User Experience Sync**, which persists app settings between sessions and is the only way to give Flex Shared mode users any sense of continuity across logins.

<!-- TODO: Screenshot - provisioning policy. Capture in NME at Endpoints > Windows 365 > Provisioning Policies > +New policy. Frame License type = Frontline + Shared Mode, Experience = Cloud App, the selected Cloud PC image, and the Manual Entra ID group assignments (group, Cloud PC size, count). -->

### Step 3: Publish apps

Once the first Cloud PC has provisioned, discovered apps appear under **Endpoints > Windows 365 > Cloud Apps** with status **Ready**. Click the publish icon, or open the row's context menu and select **Publish**, to publish an app to the Windows App. If a previously published app shows an error, the **Reset & Publish** option in the context menu retries the operation. To remove an app from the Windows App feed, use the unpublish icon or context menu option, which returns the app to *Ready*.

To remove Cloud Apps entirely, delete the Cloud App provisioning policy assignment or the assigned Entra ID group.

<!-- TODO: Screenshot - publishing. Capture in NME at Endpoints > Windows 365 > Cloud Apps. Frame the app list with the Status column (Ready / Publishing / Published) and a row's context menu open showing Publish / Unpublish / Reset & Publish (and the publish/unpublish icons). -->

### Step 4: Validate from the end-user device

Sign in to the Windows App on a test user's local device with a user that is in the assigned group. The published Cloud Apps should appear in the app feed as standalone connections. Launch one and confirm it streams from a shared Cloud PC. Without UES enabled, anything left behind in the previous session is gone.

<!-- TODO: Screenshot - end-user experience. Capture on a test user's local device in the Windows App (windows.cloud.microsoft or the installed client). Frame the published Cloud App in the connection feed as a standalone connection, plus the app window running on the local desktop. Use a non-identifying test account. -->

## Troubleshooting

The most common Cloud Apps issues, drawn from Microsoft's [Cloud Apps troubleshooting guidance](https://learn.microsoft.com/en-us/windows-365/enterprise/cloud-apps#troubleshooting):

If Cloud PCs fail to provision in the first place, work through [Troubleshoot provisioning errors](https://learn.microsoft.com/en-us/troubleshoot/windows-365/provisioning-errors) before looking at Cloud Apps specifically. If Cloud PCs provision but Autopilot Device Preparation fails to install applications, check [Autopilot device preparation monitoring](https://learn.microsoft.com/en-us/autopilot/device-preparation/tutorial/automatic/automatic-monitor) and [known issues](https://learn.microsoft.com/en-us/autopilot/device-preparation/known-issues).

## Monitoring Cloud Apps

Cloud App sessions are subject to the same management and monitoring as any Flex Shared mode Cloud PC. The primary place to watch concurrency is Microsoft's [Connected Windows 365 Flex Cloud PCs report](https://learn.microsoft.com/en-us/windows-365/enterprise/report-connected-windows-365-flex-cloud-pcs). RDP redirections and idle-timeout settings applied to the underlying Flex Cloud PCs also apply to Cloud Apps (see [redirections](https://learn.microsoft.com/en-us/windows-365/enterprise/manage-rdp-device-redirections) and [session time limits](https://learn.microsoft.com/en-us/windows-365/enterprise/windows-365-flex-cloud-pc-session-time-limits)).

<!-- TODO: Screenshot - monitoring. Capture two views: (1) Microsoft Intune admin center (intune.microsoft.com) > Reports > the "Connected Windows 365 Flex Cloud PCs" report (also reachable via Devices > Windows 365), framing concurrent connections vs. assigned Flex licenses; and (2) the matching NME monitoring view for the Flex Shared mode Cloud PCs. Redact tenant/user identifiers. -->

## Conclusion

Windows 365 Cloud Apps deliver individual applications from non-persistent Flex Shared mode Cloud PCs without giving each user a dedicated desktop. For scenarios where users only need specific tools (customer-facing staff, contractors, task workers), Cloud Apps cost less and deploy faster than a full Cloud PC per user.

Nerdio Manager for Enterprise wraps the Intune *Access only apps* provisioning flow into a single UI under **Endpoints > Windows 365**, so the admin who already manages your Cloud PCs can stand up a Cloud Apps policy, publish apps, and republish failed ones without leaving NME. The feature is in Public Preview today, so expect refinements as it moves to GA.

## References

* [Windows 365 Cloud Apps](https://learn.microsoft.com/en-us/windows-365/enterprise/cloud-apps), Microsoft documentation
* [What is Windows 365 Flex?](https://learn.microsoft.com/en-us/windows-365/enterprise/introduction-windows-365-flex), Dedicated and Shared mode overview
* [Windows 365 Flex licensing](https://learn.microsoft.com/en-us/windows-365/enterprise/windows-365-flex-license), license requirements for Cloud Apps
* [Connected Windows 365 Flex Cloud PCs report](https://learn.microsoft.com/en-us/windows-365/enterprise/report-connected-windows-365-flex-cloud-pcs), concurrency monitoring
* [Windows App](https://learn.microsoft.com/en-us/windows-app/overview), client application for accessing Cloud PCs and Cloud Apps
* [Nerdio: Windows 365 Cloud Apps](https://nmehelp.getnerdio.com/hc/en-us/articles/45339564063373-Windows-365-Cloud-Apps), NME feature overview, RBAC, and required Graph permissions
* [Nerdio: Manage and publish Windows 365 Cloud Apps](https://nmehelp.getnerdio.com/hc/en-us/articles/45339575273997-Manage-and-publish-Windows-365-Cloud-Apps), step-by-step provisioning and publishing
* [Automating New Device Setup with Nerdio Scripted Sequences](https://jensdufour.be/2026/04/01/automating-new-device-setup-with-nerdio-scripted-sequences/), related NME walkthrough
