# Activate AI on your Cloud PC – Jean-Loup & Azure

Microsoft continues to build artificial intelligence capabilities directly into the heart of Windows. Until now, these developments were mainly associated with **Copilot+ PCs**, based on an NPU. With the **AI-enabled Cloud PCs** announced at [Ignite 2025](https://techcommunity.microsoft.com/blog/windows-itpro-blog/experience-next-gen-productivity-with-windows-365-ai-enabled-cloud-pcs/4467875), Microsoft is exploring another approach: offering certain Windows AI experiences **directly in Windows 365**.

![](images/6437df25bd76.png)

This article presents a step-by-step implementation, as well as an initial review of the functionalities currently available as part of the Frontier Preview Program.

But as always, let's start with some questions and answers.

### What is an AI-enabled Cloud PC?

An **AI-enabled Cloud PC** is a Windows 365 Cloud PC configured to activate advanced Windows AI features, without depending on the local hardware capabilities of the user station:

> We're making it easier to find your documents, photos and settings in Windows 11 by introducing semantic indexing in addition to traditional indexing. You no longer need to remember file names, exact words in files, or parameter names.
> 
> [blogs.windows.com](https://techcommunity.microsoft.com/blog/windows-itpro-blog/experience-next-gen-productivity-with-windows-365-ai-enabled-cloud-pcs/4467875)

![](images/5cc76d6bb511.png)

> For example, you can use your own words to find images by typing “bridge at sunset,” documents by describing their contents, like “Europe travel budget,” or settings, like “edit my theme.”
> 
> [blogs.windows.com](https://techcommunity.microsoft.com/blog/windows-itpro-blog/experience-next-gen-productivity-with-windows-365-ai-enabled-cloud-pcs/4467875)

![](images/7eb9533a11f2.png)

This is not a virtual NPU exposed to the system, but a **Windows experience enriched by AI services running in the cloud**, then delivered via Windows 365 streaming.

### Copilot+ PC vs AI-enabled Cloud PC:

The approach to AI in Windows is based on the same principle, but since the Cloud PC is virtual and located in the Cloud, its AI is also:

- **Copilot+ PC**: physical station with local NPU (on-device AI capability).
- **AI-enabled Cloud PC**: Windows 365 workstation running in the cloud, with integrated AI experience on the Cloud PC side.

In the current state of the Frontier Preview, two features are available:

- **Improved Windows Search**

![](images/a1174c63084b.png)

- **Click to Do**

![](images/5d83d27c15ab.png)

### What is Improved Windows Search?

**Improved Windows Search** is an evolution of the Windows search engine that uses AI capabilities to interpret search intent, rather than just file metadata (name, location). Concretely, this allows:

- to carry out **descriptive** research (for example on the content of a document or an image),
- obtain more relevant results in the Windows search bar and in File Explorer,
- unify search between local files and OneDrive content, including for files not yet downloaded.

The precision of the results depends on the content, indexing and context of use:

![](images/ab310e5b6d24.png)

### What is Click to Do?

**Click to Do** is a feature that allows you to perform contextual actions based on what is displayed on the screen (text or images). Once activated:

- the user can select an element on the screen (via **Windows + click** or **Windows + Q**),
- Windows offers actions adapted to the detected content (for example copying text from an image, sending the content to Microsoft 365 Copilot, or launching associated actions).

![](images/d0910a5f9fe0.png)

###  Can everyone benefit from it already?

First, the number and type of actions available vary depending on the selected content and the current state of the Frontier Preview. Then, for the moment, the Cloud PC must respect a certain number of constraints:

- Windows 365 in Enterprise SKU
- 256 GB of disk storage
- 8 vCPU / 32 GB RAM
- Recent Windows 11 image (24H2 or later)
- Join the Windows Insider Program Beta channel
- Be deployed in one of the following Azure regions:
  - West US 2
  -West US 3
  - East US
  - East US 2
  -Central India
  - Central US
  - South East Asia
  -Australia East
  - UK South
  - West Europe
  - North Europe

![](images/33d779171068.png)

These requirements are not trivial: they guarantee that the Cloud PC has sufficient resources to run the AI services under good conditions.

Here is the [Microsoft procedure](https://learn.microsoft.com/en-us/windows-365/enterprise/ai-enabled-cloud-pcs) that we will follow in this article. Other articles, like [this one](https://www.niallbrady.com/2025/12/13/first-looks-at-windows-365-ai-enabled-cloud-pcs/), are also very good:- **[Step 0 – Reminder of prerequisites](#Etape-0)**
- **[Step I – **Windows Insider Program Activation**](#Etape-I)**
- **[Step II – Enabling AI Features via Intune](#Etape-II)**
- **[Step III – Testing of Improved Windows Search](#Etape-III)**
- **[Step IV – Click to Do Tests](#Etape-IV)**

<a id="Etape-0"></a>
## Step 0 – Reminder of prerequisites:

To carry out this exercise, you will need:

- A Microsoft tenant
- A Windows 365 Enterprise license with at least 8vCPU/32GB/256GB

Before going any further, let's start by verifying that our environment meets the functionality prerequisites for Windows 365.

To do this, go to the [Intune portal](https://intune.microsoft.com/), then the screen displaying your different Cloud PCs:

![](images/df1aef8671db.png)

Check your Cloud PC SKU:

[![](https://jlou.eu/w365-ai-enabled/images/ca1a0e37f691.png)](https://jlou.eu/?attachment_id=22769)

Verify that the Windows 11 image used for provisioning is at least version **24H2**:

![](images/63aa5a19ee9e.png)

Also verify that the Cloud PC is deployed in a supported Azure region:

![](images/894d5859ed56.png)

If this is not the case, you can very easily move your Cloud PC via the procedure explained [here](https://jlou.eu/windows-365-move-v2/).

Finally, if all these points are validated, let's start by joining the Windows Insider program.

## Step I – Windows Insider Program Activation: Windows Insider Program Activation:

Start a session on your Cloud PC, open Windows settings, then click here to join the **Windows Insider** program:

![](images/44bae980c23c.png)

Just before you can join the Windows Insider program, click on this **alert** to activate the reporting of diagnostic data:

![](images/12e1155546ee.png)

Enable the option, then return to the main Windows settings page:

![](images/1b54dfe0d381.png)

Then, click on **Start** to activate it on your Cloud PC:

![](images/a434d20b51ec.png)

Use your test user's account to join the program:

![](images/005094e6047f.png)

Reuse the account of your test user proposed in the list:

![](images/9e601797fc1a.png)

Choose the **Beta** channel, then click **Continue**:

![](images/6c572e8879f5.png)

Click **Continue** to accept the program terms related to private data:

![](images/d2b3bf2c8e05.png)

Then restart your Cloud PC:

![](images/5a62272ba7cb.png)

Once the Cloud PC has restarted, return to the Windows settings, then notice the appearance of **new updates**:

![](images/32e1a427b716.png)

Wait for all updates to fully install, then reboot if necessary. Once all installations are complete, check the Windows version of your Cloud PC:

![](images/3e557ea18fe4.png)

Note that it is also possible to use Intune to switch to the Beta channel:

![](images/ad187559d6f7.png)

Cloud PC is now up to date. The next step is to enable AI functionality through Intune.

<a id="Etape-II"></a>
## Step II – Enabling AI features through Intune:

Note that Microsoft offers another way to use an Intune policy, via a local policy, explained just [here](https://learn.microsoft.com/en-us/windows-365/enterprise/ai-enabled-cloud-pcs#cloud-pc-specifications).

In the Intune portal, go to **Windows 365**, and create a new group for your test user for this new AI feature:

![](images/0bf6398c6b96.png)

Still on Intune, go to **Windows 365**, then create a new policy **Cloud PC configurations (preview)**:

![](images/3223b8f10029.png)

Name it, then click **Next**:

![](images/4d9f6a53dc2c.png)

Enable the AI feature, then click **Next**:

![](images/e9b7b2f11c7d.png)

Filter if necessary via Tags, then click on **Next**:

![](images/a97ca74fd036.png)

Add your test user group (It is important to note that this activation is **user-based**. It will only apply to Cloud PCs meeting all technical prerequisites):

![](images/7fb6d74e3dc2.png)

Click **Create** to complete the process:

![](images/cee53739c347.png)

Notice the creation of this new strategy in the settings tab configured for your Cloud PCs:

![](images/c66f79f1c102.png)

Trigger a sync on your Cloud PC from the Intune console:

![](images/06d1e046bf48.png)

A report displaying AI functionality on Cloud PCs is available right here:

![](images/1bc766697b9a.png)

After about an hour, the AI functionality begins to take effect on the Cloud PC:

![](images/bdb1de2a5449.png)

The status starts with this:

![](images/818b493ecb7a.png)

It is at this precise moment that you will have to show a little patience in order to notice the change on the user side. It will even be necessary to restart the station:

![](images/2f9268c0805a.png)

Once the AI is in place on the Cloud PC, possibly several hours later, the status changes as follows:

![](images/016f27f66f69.png)It is even explained why certain Cloud PCs are not eligible for AI:

![](images/9fb407f82fe9.png)

This information is also available on the Cloud PC sheet:

![](images/cade8f832f1a.png)

You are finally there! All you have to do is log in again to test the changes:

![](images/11f44f8fbf7a.png)

To do this, I opened two Cloud PCs sessions side by side so that you can see the improvements, once the AI functionality is activated.

<a id="Etape-III"></a>
## Step III – Testing of Improved Windows Search

The first visible feature is **Improved Windows Search**. It fundamentally changes the way Windows interprets AI search queries.

Rather than being limited to file names or metadata, the search relies more on the **actual content of documents**, including those stored in OneDrive. It becomes possible to find files based on more natural descriptions, even if the file name is not very explicit.

In document-rich environments, the difference with traditional search is quickly noticeable.

Here is a first visual change of the different new AI search fields in Windows 11:

![](images/575599c75f0c.png)

In OneDrive, the new AI search shows files containing AVD in the name, but also images containing this same term:

![](images/2ed67788881f.png)

Still in OneDrive, the new AI search shows files containing SYNNEX in the name, but also photos containing this same term:

![](images/7a450716ac04.png)

This new AI search function works quite well I must say:

![](images/c03978298b02.png)

Even objects are easily identified in the photos reported in the new AI search:

![](images/e612cec2f1b5.png)

Now let's move on to **Click to Do**.

<a id="Etape-IV"></a>
## Step IV – Click to Do tests:

**Click to Do** offers a different approach. The goal is to reduce the number of steps needed to interact with content visible on the screen. Once the application is launched:

- the user can select text or an image,
- contextual actions are proposed,
- certain actions can be integrated with Microsoft 365 Copilot.

In the current state of the preview, **Click to Do must be launched at least once** after each restart of the Cloud PC to be fully operational:

![](images/5c3ee0f632d8.png)

To do this, find it in the menu of your updated Cloud PC:

![](images/f71cea4d1da3.png)

Once launched, it is possible to browse websites containing images of text, press the **Windows key + mouse click** whenever you want to interact with the AI.

This will give you options to take actions on what the AI sees, like copying text into an image for example:

![](images/959a5ccdd79a.png)

The text copied from the image is reproduced quite well thanks to AI:

![](images/7f2f504e1065.png)

It is also possible to take an image present on a web page, and automatically remove the background using AI:

![](images/749e26d75f38.png)

It is even possible to use text to prepare a Copilot prompt in Word:

![](images/b808a7485e20.png)

Other functions are visible, but are not yet operational for Cloud PCs, like this one:

![](images/10b5527d3d3b.png)

For the moment, nothing changes in Microsoft 365 Copilot, this is also confirmed in the Microsoft documentation:

![](images/34f15e40ca92.png)

Finally, Microsoft has made available a [problem resolution page on this new feature](https://learn.microsoft.com/en-us/troubleshoot/windows-365/windows-365-ai-enabled-cloud-pc-known-issues), if necessary.

###  Conclusion

**Windows 365 AI-enabled Cloud PCs** illustrate a clear direction: making the cloud the main vector for disseminating Windows AI innovations. Rather than conditioning these features on specific hardware, Microsoft chooses to integrate them directly into the Cloud PC experience, under IT control.

Several elements still need to be kept in mind:

- Features are still in **Frontier Preview**
- The AI scope remains deliberately limited
- Availability is highly dependent on Azure region and sizing
- Certain behaviors may change without notice

At this stage, this is still an exploratory approach. Nevertheless, the technical and operational foundations suggest interesting potential for Windows 365 environments in the medium term, such as [Windows 365 for Agents](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-for-agents-unlocks-secured-scalable-ai-automation/4468107):