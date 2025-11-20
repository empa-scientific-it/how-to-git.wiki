Astro Starlight supports adding tabs via a [built-in component](https://starlight.astro.build/components/tabs/).

1. Import the component with `import { Tabs, TabItem } from "@astrojs/starlight/components";`
2. Add a `<Tabs>` tag, and then inside as many `<TabItem>` elements as the tabs you want to add

## Example: Add tabs to `01-repository.mdx`
Here's a section of the page **without** tabs:

```markdown
### Create a repository

To start the tutorial, we need to create a repository.
The repository will serve as a place to store our text file.

To create a repository, please go to your GitHub account, select the "Repositories" tab and click on the green "New" button.
Alternatively, you can click on [this link](https://github.com/new).

In the newly opened page, please fill in the following fields:

<Steps>

1. Set the **repository name** to `git-tutorial`

2. Set the **description** to `Git tutorial` (optional)

3. Make sure the **visibility** is set to _Public_ (default)

4. Leave the rest of the options set to default

5. Click on the green button "Create repository"

</Steps>

Congratulations, you have created your first GitHub repository!
The repository is empty, so we need to add a file to it.
```

Change it to

```markdown
### Create a repository

<Tabs syncKey="platform">
  <TabItem label="GitHub" icon="github">
    To start the tutorial, we need to create a repository.
    The repository will serve as a place to store our text file.
    
    To create a repository, please go to your GitHub account, select the "Repositories" tab and click on the green "New" button.
    Alternatively, you can click on [this link](https://github.com/new).
    
    In the newly opened page, please fill in the following fields:
    
    <Steps>
    
    1. Set the **repository name** to `git-tutorial`
    
    2. Set the **description** to `Git tutorial` (optional)
    
    3. Make sure the **visibility** is set to _Public_ (default)
    
    4. Leave the rest of the options set to default
    
    5. Click on the green button "Create repository"
    
    </Steps>
    
    Congratulations, you have created your first GitHub repository!
    The repository is empty, so we need to add a file to it.
  </TabItem>

  <TabItem label="Gitlab" icon="gitlab">
      Same thing for Gitlab here...
  </TabItem>

</Tabs>
```

Here's the result:

<img width="783" height="769" alt="2025-11-20-105658" src="https://github.com/user-attachments/assets/ca042bf2-0578-4104-9b73-87748b2b9e7e" />

### Notes
- You can add the `icon` parameter to a `<TabItem>` to add an icon from [Starlight's built-in set](https://starlight.astro.build/reference/icons/#all-icons)
- The `syncKey` parameter to the `<Tabs>` component allows `<TabItem>` belonging to the same parent to be in sync **on the same page**

