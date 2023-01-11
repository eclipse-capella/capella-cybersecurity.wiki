## Customize Security Needs and Threats Kind

The Security Needs and the Threats Kind are now customizable by adding new EnumerationPropertyLiterals in the CybersecurityConfiguration package as in the image:

![image](https://user-images.githubusercontent.com/34767327/211792732-89062104-83d8-4721-8d18-7d41360ba4ca.png)
 
![image](https://user-images.githubusercontent.com/34767327/211792770-6fb2055b-c7a1-4c66-ace1-fd45afbcbd9d.png)

## Added Supporting Assets Layer in PAB, and Threats tool

A new tool that enable to insert/remove Threats was added in the layers Primary Assets and Supporting Assets. The mapping style of Primary Assets and Threats in PAB is displayed as ellipse to avoid confusion with the Functional Chains.

![image](https://user-images.githubusercontent.com/34767327/211792848-6a9e976d-9a4f-4ccb-9145-ae91c73139c9.png)

When "Supporting Assets" layer is active, the following elements are highlighted:

- Components that have allocated functions
- CEs that have allocated FEs
- PLs that have allocated CEs that have allocated FEs
- Components that are deploying the component that are allocating functions AND are of type Node

When "Assets" layer is active, the following elements are highlighted:

- Functions and FEs of the PrimaryAsset that is threatened by the displayed Threat

![image](https://user-images.githubusercontent.com/34767327/211793018-dbdb4629-e7ab-46ce-984e-5efa51917f50.png)

## Add Functional Chains in Functional Primary Assets

Beside being able to select Functions, now, the Functional Primary Assets allow adding Functional Chains:

![image](https://user-images.githubusercontent.com/34767327/211793121-3a505e14-c2b4-4276-9fcf-79aab84e19cf.png)

