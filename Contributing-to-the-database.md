This page goes through the steps for adding a new tool to the database. It assumes you have already set up the repository as described on the setting up page.

> **A note on committing**
>
> To maintain a record of changes to the database we typically make a commit after each change.
> This process is semi-automated and the scRNA-tools app will pre-fill a commit message for you.
> Please follow the instructions in this template.
> In many cases you will need to make small changes to this message to fill in some information such as the name of a software repository.
> Even when all the information is provided it is **important to edit the message** in some meaningful way (not whitespace).
> If you don't the commit will fail and the template message will be lost.
> This is not the end of the world but it does mean you will have to complete it from scratch.
>
> Commit messages that start with "New tool:" or "Update:" will be automatically tweeted from the scRNA-tools [Twitter account](https://twitter.com/scRNAtools).
> For this reason it is important to make sure they are Twitter appropriate by following the template.

# 0 - Update database

Before making any changes it is important to make sure you have the most recent version of the database. To do this run the following `git` commands:

```bash
git fetch upstream         # Get updates from the main repository
git rebase upstream/master # Add updates to your repository
git push origin master     # Push your local repository to GitHub
```

If there are any conflicts these should be resolved before continuing.

# 1 - Make your contributions

You can now make your contributions to the database.

> **Note:** You may be asked to check matching package repositories. See the checking repositories section of the scRNA-tools app page for more details.

## Adding tools

To add a new tool run the following command:

```bash
./scrnatools add
```

Follow the prompts to add the required information. The app should make sure that what you have added is correct. If you are unsure at any stage have a look at existing entries on the website (or by using `./scrnatools search`) or contact the scRNA-tools team.

When you have finished adding the tool you will be asked to confirm the information is correct. If you notice something is not quite right enter `n` and you will be able to update it. After you are happy with everything enter `y` and the tool will be saved to the database. A `git` commit will then be performed with a template message. Most of the information should already be completed for you but please edit the description if necessary so that it is not too long (~80 characters) and is on a single line.

## Updating a tool

To update an existing tool run the following command:

```bash
./scrnatools update
```

Enter the name of the tool you want to update (you can also supply it directly to the command above). Follow the prompts to select which information you want to update. You can continue to update multiple fields until you are done. The app should make sure that what you have updated is correct. If you are unsure at any stage have a look at existing entries on the website (or by using `./scrnatools search`) or contact the scRNA-tools team.

When you have finished updating the tool you will be asked to confirm the information is correct. If you notice something is not quite right enter `n` and you will be able to update it. After you are happy with everything enter `y` and the tool will be saved to the database. A `git` commit will then be performed with a template message. Please edit the section in the template to describe what you have changed, making sure you include the name of the tool.

## Checking repositories

To check whether any new package repositories can be found for existing tools run:

```bash
./scrnatools check
```

This command will check if any repositories with similar names can be found for each tool and ask you to confirm if they are correct by entering `y` or `n`. Make sure you check the website for that repository before making a decision. If you confirm a new repository it will be added to the database and commited. Please edit the commit message to add the type of repository (e.g. CRAN, PyPI, Bioconductor). At the end of the process there will be a final commit to capture any ignored repositories. Please remove the datestamp in this message.

Running the `check` command is not required for all changes so feel free to skip it if you don't feel comfortable confirming repositories.

# 2 - Make a pull request

> If you have not made all your changes in one session please run the commands in step 0 to make sure you have the most recent version of the database before performing this step.

Push the changes you have made to your fork on GitHub:

```bash
git push origin master
```

Open the web page for your fork in your browser. There should be a banner saying that you have made changes and suggesting you make a pull request. Click the green "Create Pull Request" button and enter a small description of the changes you have made. Submit the pull request. The scRNA-tools teams should get back to you quickly to accept your changes or let you know if there is anything else you need to do.

That's it, you have just contributed to the scRNA-tools database!
