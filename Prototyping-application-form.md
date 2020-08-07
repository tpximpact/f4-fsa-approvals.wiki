# Overview
The approvals application form is currently completely paper-based. It is a Microsoft Word document that is downloaded, printed and sent by the FBO to the FSA. This is not ideal, as it requires that users have a word processor that supports this format. We identified early in the project that the approvals application form would be a candidate for prototyping. Many other Government services are going digital and the introduction of accessibility legislation means there is a need to provide suitable tools to allow for user completion. We identified that the Government Digital Service (GDS) Prototyping Toolkit would be ideal for testing our hypotheses. The GDS Prototyping Toolkit is a tried and tested set of tools designed for prototyping and made accessible. By leveraging this we were able to build a digital application form in a short amount of time. The first step for this prototype was to move the form as-is to the digital format, this was completed in Week 2 and was a proof of concept to ensure that this approach would be viable for the prototyping and how a relatively small first step could transform the service for users. Moving on through the project we returned to the beginning with the form - how the flow could look. Given that we have a digital solution, we now had a lot more options available:
- We are able to conditionally show the user questions based on the answers they give
- - This has been incorporated into the prototype and is shown clearly in the [form flow document](https://miro.com/app/board/o9J_kpUXKYg=/)
- - Users will be given different paths through the form based on their answers, for example the type of business a user is running, the type of application the user wishes to complete, or the type of establishment and animals going through it will give different follow-on questions.
- - This could be extended further by allowing the user to skip through whole sections and have some areas auto complete - for instance in the case of an additional approval the user could simply enter the current approval number and then the exisiting data would be brought back - there would be no need to ask the user for this information again when the FSA already has it.s


## Results and feedback
The application form was put through the WAVE accessibility checker (after hearing that the Digital team use this tool). The results were very positive, only flagging issues that came from developer error due to the speed of development. The result is an accessible, digital form that could be taken to the next step in development.

Our research shows that the digital literacy of FBOs is varied from good to very poor. A digital form must address this, and the design patterns that are used by the GDS Prototyping Toolkit have taken this into consideration. Things like using plain and simple language in the questions and limiting the number questions shown at once to a user reduce the cognitive load - the mental effort required - for the user and therefore lead to a more usable form. Again, this has been tested by the GDS team and the toolkit is the result of a large team working with many users to provide a solid solution. It should be used as a starting point for any further development of a digital application form.

During the latter stages we presented the data team with the form and asked for feedback. This was positively received however they would like to see form validation happening going forward.






 This has benefits for the user as well as drawbacks. On the positive side having a paper form allows FBOs to complete it in their own time, they are not constrained by timing out or exiting an online system (this can be addressed by introducing a login system to the application form (not prototyped)).
However the negatives of the physical form and the opportunities presented with a digital solution outweigh this negative. Paper based applications require the approvals team to manually check and enter data into various systems throughout the process - a digital solution can alleviate many of these issues by automating checks and moving data to the correct systems upon submission. 

A digital form gives the following opportunities:
- Validation
- Automation upon submission - putting data where it should be automatically, carrying out background checks.
- Contextual help for the user
- Accessiblity
- Usability
- Tailoring the user flow depending on their requirement

Alongside the form, the FBO must submit additional documentation - HACCP, floor plans, geographical locations adn various other documents. These currently can be recieved by the team via email or post (or in some cases faxed) after the application has been sent in. By allowing these to be submitted in a digital form we are providing ease of use for the team and FBOs, improved security and efficiency.

## Goals
