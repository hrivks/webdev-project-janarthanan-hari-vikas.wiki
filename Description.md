# WriteMe.md

Online README.md markdown editor for GitHub
- Visually create README.md file
- Full list of GitHub supported markdown
- Live WYSIWYG preview as you type
- Template support: Create templates and reuse them across projects. Create uniform headers, footers, and text elements common to you, your team or your organization.
- Image and Icon support: Choose from thousands of icons or upload your custom image
- Set custom sizes for your images and icons
- Stay Connected: Push created mark-up directly to Git. Of course, you can also download the markup and push it yourself
- Save Draft and resume later
- Text Emoji and Glyphicon support
- Tenancy: Globally manage default templates and license for all projects in your organization

***
### Problem Statement
In GitHub, README.md is the file shown on a repository’s home page containing information about the project, license, author, organization etc. The markdown is not obvious and can be time consuming to format manually. Also, since GitHub does not load custom stylesheets, displaying an image of custom size is quite tedious.
In addition, large organizations may require a common README template with a universal header, footer and license across all their projects.

***

### Proposed Solution
A WYSIWYG editor for README.md file with options to select available GitHub supported markdowns, embed images, links. Also the capability to create templates that can be reused across multiple projects.
Ability to directly push to Git.
For large organizations, the ability to impose a common template and license across all their projects.

***

### Domain Objects
- **Markdown** : The markdown created by the user for a repository
- **Template** : A predefined markdown format that can be saved, reused and customized.
- **Markdown Image** : Custom images embeddable in a markdown
- **Project** : Represents a GitHub repository
- **Tenancy** : Represents a Organization / Company / Developer group or community

***

### Human Users
- **Member** : Primary user who creates markdowns
- **Project Owner** : User who creates and manages projects
- **Tenancy** : User who manages all projects of an organization

***

### User Goals
**Member** can
- Create markdown for a project
- Use an existing markdown and customize it
- Upload custom images to be embedded into the markdown
- Save a markdown and work on it later
- Create and save markdown templates
- Submit a markdown for approval (if approval workflow is set up)
- Push markdown to Git or download markdown

**Project Owner** can
- Create a project and integrate it with GitHub
- Add members to the project
- Define a default template for the project
- Approve / Reject a mark-up created by a member before pushing to GitHub

**Tenant** can
- Add Project Owners and members to the tenancy
- Add additional tenant users to tenancy
- Deactivate tenancy
- Globally define templates – header / footer images and text for all projects

***

### Relations

**Between Users**

<table>
	<tr>
		<th></th>
		<th> Member </th>
		<th> Project Owner </th>
		<th> Tenant </th>
	</tr>
	<tr>
		<td> <b>Member</b> </td>
		<td> - </td>
		<td>
			Works under Project owner <br/> <br/>
			Submits markup for approval
		</td>
		<td> 
			Works under tenant <br/> <br/>
			Obtains access from tenant			
		</td>
	</tr>
	<tr>
		<td> <b>Project Owner</b> </td>
		<td> 
			Assigns members to project <br/> <br/>
			Grants access
		</td>
		<td>
			-
		</td>
		<td> 
			Works under tenant <br/> <br/>
			Assigned to project by tenant <br/> <br/>
			Obtains access from tenant
		</td>
	</tr>
	<tr>
		<td> <b>Tenant</b> </td>
		<td> 
			Creates Members<br/> <br/>
			Assigns members to projects
		</td>
		<td>
			Creates Project owners<br/> <br/>
			Assigns project owners to projects
		</td>
		<td> Adds additional tenant users to tenancy </td>
	</tr>
</table>

**of Users With Domain Objects**

<table>
	<tr>
		<th></th>
		<th> Markdown </th>
		<th> Template </th>
		<th> Markdown Image </th>
		<th> Project </th>
		<th> Tenancy </th>
	</tr>
	<tr>
		<td> <b>Member</b> </td>
		<td>
			Creates markdown <br/> <br/>
			Saves markdown <br/> <br/>
			Shares markdown <br/> <br/>
			Publishes markdown <br/> <br/>
		</td>
		<td> 
			Creates templates <br/> <br/>
			Uses templates <br/> <br/>
			Shares templates <br/> <br/>
			Publishes markdown <br/> <br/>
		</td>
		<td> 
			Uploads Image <br/> <br/>
			Uses image <br/> <br/>
			Customizes image siz <br/> <br/>
		</td>
		<td> 
			Is part of project
		</td>
		<td> 
			Is part of tenancy
		</td>
	</tr>
	<tr>
		<td> <b>Project Owner</b> </td>
		<td>
			Approves markdown <br/> <br/>
			Shares markdown <br/> <br/>
			Publishes markdown <br/> <br/>
		</td>
		<td> 
			Mandates templates
		</td>
		<td> 
			Uploads Image <br/> <br/>
			Uses image <br/> <br/>
			Customizes image siz <br/> <br/>
		</td>
		<td> 
			Manage a project
		</td>
		<td> 
			Is part of tenancy
		</td>		
	</tr>
	<tr>
		<td> <b>Tenant</b> </td>
		<td>
			Approves markdown <br/> <br/>
			Shares markdown <br/> <br/>
			Publishes markdown <br/> <br/>
		</td>
		<td> 
			Creates global templates  <br/> <br/>
			Mandates a global template for all projects
		</td>
		<td> 
			Uploads Image <br/> <br/>
			Uses image <br/> <br/>
			Customizes image siz <br/> <br/>
		</td>
		<td> 
			has multiple projects
		</td>
		<td> 
			Is part of tenancy
			Manages tenancy
			Adds / Removes users to tenancy
			Deactivates a tenancy
		</td>		
	</tr>
</table>

**Between Domain Objects**

<table>
	<tr>
		<th></th>
		<th> Markdown </th>
		<th> Template </th>
		<th> Markdown Image </th>
		<th> Project </th>
		<th> Tenancy </th>
	</tr>
	<tr>
		<td> <b>Markdown</b> </td>
		<td> - </td>
		<td> 
			Part of template <br/> <br/>
			Reused in multiple templates
		</td>
		<td> 
			Contains images
		</td>
		<td> 
			Exists in a project
		</td>
		<td> 
			-
		</td>		
	</tr>
	<tr>
		<td> <b>Template</b> </td>
		<td> Consists of markdown </td>
		<td> - </td>
		<td> 
			Contains images
		</td>
		<td> 
			Exists in a project
		</td>
		<td> 
			Exists in tenancy
		</td>
	</tr>
	<tr>
		<td> <b>Markdown Image</b> </td>
		<td> Part of markdown </td>
		<td> Part of template</td>
		<td> - </td>
		<td> 
			Exists in a project
		</td>
		<td> Exists in tenancy </td>
	</tr>
	<tr>
		<td> <b>Project</b> </td>
		<td> Contains markdown </td>
		<td> Contains templates</td>
		<td> - </td>
		<td> - </td>
		<td> has a license</td>		
	</tr>
	<tr>
		<td> <b>Tenancy</b> </td>
		<td> - </td>
		<td> Contains all template</td>
		<td> Contains all Images </td>
		<td> Contains all projects</td>
		<td> - </td>		
	</tr>
	
</table>

### UML
![](https://raw.githubusercontent.com/hrivks/blob/master/WebDev%20Project%20UML.png)

### APIs
* GitHub api : retrieve repositories and commit README.md files
* IconFinder api : search and include icons