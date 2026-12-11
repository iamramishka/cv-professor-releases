# CV Professor

CV Professor by Vinyup is a Windows workspace for job seekers and CV writers. Build a career profile once, then use it to prepare a CV, a cover letter tailored to a vacancy, and copy-ready LinkedIn profile text. The app opens in your usual browser and stores your workspace on your PC.

## Download and install

This repository hosts official Windows installers. The first public installer is pending. Once a version is published, open [Releases](https://github.com/iamramishka/cv-professor-releases/releases), select the version you want, and download the setup executable under **Assets**.

Use an x64-compatible Windows PC with a working TPM for device licensing. Run the installer with administrator permission so it can install the licensing service. Launch CV Professor to open the workspace in your browser.

## First session

1. Open the sample PDF on the activation screen to check that you can view documents.
2. When you are ready to work, select **Start free 1-hour trial**. The trial is tied to your PC. Reinstalling preserves the original expiry time.
3. In **Settings**, select an AI provider. For a cloud API, supply your own API key and check your provider's usage charges. For local generation, install Ollama, download a suitable model, and select it in Settings. Claude Desktop mode also lets you copy a prepared prompt and import the reply manually.
4. Add a profile, review the career details, and create an application for a specific vacancy. If you work for a client, record their consent before sending their information to an AI provider.
5. Review and correct the draft before exporting a CV or cover letter as a PDF, or copying the LinkedIn text into your profile.

## Annual licenses

Personal is designed for one applicant. Professional supports multiple client profiles. To activate an annual license, copy the license request from the activation screen, contact Vinyup for the matching code, and enter it under **License code**.

## Privacy and backups

Profiles, uploaded files, and generated documents are stored locally. By default, the workspace is under `%LOCALAPPDATA%\AICareerStudio\`. Saved provider API keys are held in Windows Credential Manager.

Cloud AI requests send relevant source material to the selected service, which can include identifying details from a CV. For on-device generation, use Ollama with a local model. Keep backups and exported documents in a location you control.

## Support

Contact [Vinyup support](mailto:hello@vinyup.com) for installation, activation, or privacy questions. For an installation issue, include your Windows version, the installer version, and the error message. Keep CVs, client details, API keys, and activation codes out of public GitHub issues.
