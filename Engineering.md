## Reading materials
* [What is the Sign In Canada Platform?](https://connect.canada.ca/en/discover/index.html)
* [GC ICAM framework](https://canada-ca.github.io/gc-icam_gija-gc/docs/icam_framework-en.pdf) - [interactive map](https://canada-ca.github.io/gc-icam_gija-gc/en)
* [GC ICAM security guidance](https://www.cyber.gc.ca/en/identity-credential-and-access-management-icam-itsap30018)
* [User authentication guidance for information technology systems](https://www.cyber.gc.ca/en/guidance/user-authentication-guidance-information-technology-systems-itsp30031-v3)
* [CIAM private sector](https://www.pingidentity.com/en/resources/blog/post/what-is-customer-identity-and-access-management-ciam.html)
* [OpendID Connect](https://openid.net/connect/)
* [SAML](https://wiki.oasis-open.org/security/FrontPage)
* [CATS](https://canada-ca.github.io/CATS-STAE/)
* [WebAuth](https://www.w3.org/TR/webauthn-2/)


## Technologies of this solution (on maintenance mode)

### v1
* [Gluu](https://gluu.org/)
* [Gluu Passport](https://github.com/sign-in-canada/gluu-passport/) (based on NodeJs, PassportJs, and Express)
* [Couchbase](https://www.couchbase.com/)
* [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/) ([Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview?tabs=net) and [Log Analytics](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview))
* Azure DevOps (CI/CD pipeline)
* Azure TBS IMTD tenant 


## Accesses
* Github - https://github.com/sign-in-canada/
* Team Sharepoint - https://056gc.sharepoint.com/sites/DigitalIdentity-Identitnumrique
* SIC mailing lists: [Signin-AuthentiCanada-Ops@tbs-sct.gc.ca](mailto:Signin-AuthentiCanada-Ops@tbs-sct.gc.ca) and SICT@tbs-sct.gc.ca
* TBS -pc account (to manage our [Azure subscription](https://techcommunity.microsoft.com/t5/azure/understanding-azure-account-subscription-and-directory/m-p/34800))
* Azure DevOps
* Miro
* Slack
* MS Teams chat
* OCIO DL


## How to start developing
- Launch a dev environment using [DevTest Labs](https://azure.microsoft.com/en-ca/products/devtest-lab)
- Update network security group to add your personal IP address with port 22 connectivity i.e. SSH
- Install `Remote - SSH` extension for VS Code. Add this line: `LocalForward  18091 127.0.0.1:18091`
- Connect to host in VS Code
- Edit files and test
- Have a local git repo and copy the changes to it if a new build needs to be created

To access your local Couchbase goto https://localhost:18091/ui/index.html user:`Administrator` pw: `ASK US`
To access the Gluu console goto https://dev3-auth.id.alpha.canada.ca/ user: `admin` pw: ASK

### To deploy a new build

* You'll need to start the VM from the Azure portal
* sudo to root
* edit /opt/staging/install.params and update the version number (latest is 1.4.35)
* run /opt/staging/install.sh
* When it's done, update the file permissions so your VSCode can make changes: `chmod -R o+w /opt/gluu-server/opt/gluu/jetty/oxauth/custom`

### How we use TBS IMTD Azure

There is a IMTD Azure Global Enrollment Account/Subscription, most of their production workloads run under TBS Global. We managed to have our own subscription for Lab/Dev called TBS-DigID-Dev. All those subscriptions have stringent deployment policies. 