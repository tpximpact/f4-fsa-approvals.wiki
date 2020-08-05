A “modern approvals service” is digital first. The backlog recommendations are presented on the basis that the FSA prioritises digital application and communication.  

Digital skills and confidence, especially amongst external users, is not high, so consideration must be given for [assisted digital support](https://www.gov.uk/service-manual/helping-people-to-use-your-service/designing-assisted-digital) options. 

**Goal:** enable consistent and accessible user experience and reliable and timely tracking of approvals applications. 

**Requirements:** 

*   improving the flow and integration of approval application data
*   facilitating better tracking of applications
*   reducing manual overheads for managing the service
*   meeting internal and external user needs through the application process

**Frustrating Themes:** 

*   Manual, Pressured = digital / data-driven application process (application form, FBO view, workflow enabled)
*   Fragmented, Fractured, Isolated = digital case management (single source of truth)
*   Value = service recommendations priorities 
    * Measure for outcomes
    * Enable Food Business Operators
    * Operate across silos

**Premise:** improve data capture to support improved data flow

---

1. Iterate and user test the **digital application process** (not simply form) for new and extended approval applications, testing for 

    * accessibility standards compliance (including ease of use for users who are not digitally confident)
    * contextually relevant guidance notes
    * question flow and branching
    * appetite for data sharing (to support direct integration with other government services, such as Companies House)
    * likely intervention points for value-added manual assistance 
    * clarity of language and consistency with supporting literature and guidance
    * obtaining relevant application information at the right time in the right format to support digital processing


2. **Make approval applications data available to other systems**

    * Verify approvals data model against FSA data standards
    * Extend data standards to support approvals status modelling and reference lists
    * Isolate and construct [approvals application database](https://github.com/notbinary/fsa-approvals/wiki/Future-Technology-Recommendations#exposing-and-linking-to-fsa-data-via-apis)
    * Develop API to support approval application data flow and integration

3. **Investigate workflow tooling options** to serve as the separate engine behind applications

    * use the [scorecard](prototype-story-mapping) to assess functional suitability of existing tools
    * incorporate other investment decision factors (such as accessibility compliance, secure interoperability, cost of support and other IT Management Board requirements)
    * use the workflow design and data models to prototype relevant complex workflows
    * compare across tooling options (including PowerAutomate and K2 Workflow)

4. **Iterate and user test case management interface**, testing for 

    * accessibility standards compliance
    * relevance of key decision making information on caseload view
    * permissions and visibility across teams
    * extensibility for other lifecycle stages

5. **Automate operational reporting** 

    * make data available to existing reporting tools, such as PowerBI
    * build and schedule relevant key performance reports
    * make available through reporting dashboard or by automated distribution

6. **Streamline FVL visit report**

    * Migrate away from paper-based reporting to online digital reports 
    * Simplify and dynamically generate based on activities to be approved
    * Pre-populate with approval application data (such as establishment contact and address, approvals sought, FVL)
    * Consider using similar tooling as per audit

7. **Develop FBO gateway roadmap** 

    * Extend digital application form to secure FBO gateway / portal
    * Enable support for draft / saved applications
    * Expose relevant parts of case management view to support application progress tracking 
    * Enable notifications options
    * Support updating supporting documentation (by FBO) and sharing of reports (by FSA)
    * Extend for

        1. FBO self-serve administration 
        2. other in-life processes, such as audit, Statement of Resource, charges and invoicing 

8. **Set out** **accessibility commitment roadmap** 

    * adopt [GDS-style accessibility statement](https://www.gov.uk/government/publications/sample-accessibility-statement)
    * ensure potential solution providers have clear, committed and timely accessibility roadmaps 
    * undertake and incorporate [assisted digital support](https://www.gov.uk/service-manual/helping-people-to-use-your-service) research 

9. **Assess lifecycle data needs in review of E&P** 

    * approvals applications data (including where establishments are pre-approval)
    * [lifecycle stages](service-blueprint#service-lifecycle-stages-and-jobs-to-be-done), status and triggers from other processes
    * approval application audit trail
    * data management support for retention policies and dealing with subject access requests

10. Investigate smarter **template management** solutions

    * single and authoritative version-controlled content source 
    * integrate with snippets of official text (such as from legislation)
    * reusable for different processes (eg, approvals and audit)
    * reusable in different contexts (eg, web pages, controlled forms, formal correspondence)

11. **Ringfence advisory visits** 

    * separate advisory visits from approval lifecycle to support more fluid processes and a less stop-start experience for both FBOs and the FSA
    * revisit business model around visits
    * distinguish FSA and other sources of expert guidance
    * define and publish “what we don’t tell you in an advisory visit”
    * research what an FBO wants to know about during the approval process 
    * define and publish checklist and FAQ, presenting in context as part of application process