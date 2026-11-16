# Round 3: A/B testing

## User Feedback Results and Next Steps

The conclusion from the second round of user testing involves improving the prototype and tasks more then the design itself. Some design changes will still be made to polish the UI and components. In addition, I will be adding a guided tour feature and overview screen.

Main changes to components and details that come from feedback include:

- Change the date filter so users can add the end date or remove it (there seems to still be some hesitation and confusion with this specific filter)
- show how many rows are being downloaded
- Improve prototype to reduce bugs

For the A/B testing, I will be keeping the guided tour the same but changing the navigation between the table and the overview screen and adding more contrast (dark translucent bg) to the tour guide. 

<img alt="image 1" src="https://github.com/user-attachments/assets/431d48a9-be2c-4060-8d10-35b7fe3bf738" width="50%" />
<img  alt="image" src="https://github.com/user-attachments/assets/98de10e7-e414-4bcb-a7fa-fa3d12a6c758" width="50%"/>


## New Features

<img  alt="image 2" src="https://github.com/user-attachments/assets/a450ee9b-beee-4919-a2e1-d6cc369f1ea2" width="50%" />


### Navigate bar

#### Overview Screen brainstorm ideas

- toggle between dashboard and table?
- tabs
- side navigation bar
- top navigation bar
- expand to full window and have a simplified version on the table on the dashboard

In conclusion, because the main table is dense with information, I wanted to save space with the vertical or horizontal nav bar. The toggle idea was abandoned because toggle are not conventional for this context. The expand to a full window idea was abandoned on the ides that the table is a view that's often used there for should have an easier path to access it.

The vertical nav bar purposely doesn’t expand but rather show the tab title on hover. The idea behind this decision was to save as much space for the dense table.

<img  alt="image 3" src="https://github.com/user-attachments/assets/c3885d38-007b-4ed9-96e7-6f4468e1cc3c" width="50%"/>


### Dashboard

#### What Graphs to showcase ?

I concluded the dashboard should have two purposes. 

1. give an overview of the **overall achieve**
    1. A global view of all artifact status
    2. A global view of all low, moderate and high tickets
    3. A global view on how many ticket have been opened on a span of time
2. give an overview of the **archivist's** artifact and ticket they are in charge of
    1. A list of all tickets assigned to archivist
    2. A view of tickets status assigned to archivist

I also believe the dashboard should be filterable so that users can digest the information to a smaller level. Example, they want to see all the low tickets assigned to them.

#### Overview Requirements

- as a user I want to be able to get and overview of the number of tickets open so i can see that we have a health normal amount. This way i can spot abnormality if too many tickets are being made, we can flag that there is an issue with the museum
- As a user I want to be bale to see the ratio of good, low, moderate and high status of all my artifacts
- as a user I want to be able to filter the graphs by all categories
- As a user I want to be able to see what artifact are assigned to me at a quick glance
- As a user I want to be able to see how many of my tickets are urgent (high) , medium and low priority (low status)

<img  alt="image 4" src="https://github.com/user-attachments/assets/18ebb7f6-eca4-4ff0-8b9f-5b9e9d64a5c3" width="50%" />

### Guide tour

#### Research on guided tours

Research link: [https://uxdesign.cc/user-onboarding-practices-that-you-cannot-miss-dff86a5c966a](https://uxdesign.cc/user-onboarding-practices-that-you-cannot-miss-dff86a5c966a)

#### Article summary Notes

https://www.nngroup.com/articles/onboarding-tutorials/

**Push Revelation:** 

- “reveal new information out of context, without any specific indication that the user would benefit from the information *at that moment”*

**Pull** ****revelations** 

- help content triggered by some signal that the user would benefit from that information at that moment.
    1. **Make it easy to dismiss (and recall) the help content**
    2. **Use [progressive disclosure](https://www.nngroup.com/videos/progressive-disclosure/) in the help content.** Make the existence of the contextual help visible, but do not overwhelm the user with detail until they ask for it.
        
       
<img  alt="image 5" src="https://github.com/user-attachments/assets/69e53002-e83e-470b-8159-470d0ef10e39" width="50%" />

#### Conclusion

- I’ll be using a mix of contextual pop ups and Pull **revelations
- What, why and when will they pop up happen:
    - To explain user tickets
        - when: at the start of user flow since tickets play a vital role in their job and should be explained as soon as possible
    - To explain users logs
        - when:  usually on the job , if the archivist edits an artifact, they must log the changes. So the guide will appear when the user make their first edit to the artifact.
    - Showcase the ability to filter the dashboard
        - when: at the start of user flow since we want them to explore the dashboard
    - Show that user can download selected table rows
        - when: during user testing, users understood that they could download a full table but a table of the selected row was a new concept to some of them. So the guide will pop up when users multi select rows.
    

## Google Form

[https://forms.gle/fKKYHsTzPqQY1AKh7](https://forms.gle/fKKYHsTzPqQY1AKh7)

## Prototype Link for A/B testing

Test A

[https://www.figma.com/proto/OIb3sJYGAM9mj0kRHmKwN5/CART-498-Artivault?node-id=609-47012&t=4X7gPk0vmzaNtGrl-1&scaling=contain&content-scaling=fixed&page-id=528%3A20679&starting-point-node-id=609%3A47012&show-proto-sidebar=1](https://www.figma.com/proto/OIb3sJYGAM9mj0kRHmKwN5/CART-498-Artivault?node-id=609-47012&t=4X7gPk0vmzaNtGrl-1&scaling=contain&content-scaling=fixed&page-id=528%3A20679&starting-point-node-id=609%3A47012&show-proto-sidebar=1)

Test B

[https://www.figma.com/proto/OIb3sJYGAM9mj0kRHmKwN5/CART-498-Artivault?node-id=614-47066&t=4X7gPk0vmzaNtGrl-1&scaling=contain&content-scaling=fixed&page-id=528%3A20679&starting-point-node-id=614%3A47066&show-proto-sidebar=1](https://www.figma.com/proto/OIb3sJYGAM9mj0kRHmKwN5/CART-498-Artivault?node-id=614-47066&t=4X7gPk0vmzaNtGrl-1&scaling=contain&content-scaling=fixed&page-id=528%3A20679&starting-point-node-id=614%3A47066&show-proto-sidebar=1)