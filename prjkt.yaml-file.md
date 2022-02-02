### `prjkt.yaml` file

It's a simple file you can store in the root folder and does stuff after repo has been cloned.

<details>
<summary>Just show me an example file</summary>

Here's what a basic config would look like for a js project
```yaml
welcome_message: "Getting things ready for ya mate"

actions:
  - 
    name: Deleting readme, prjkt.yaml, lock file(s)
    type: delete
    files: README.md, prjkt.yaml, *lock*
  -
    name: Install dependencies
    type: exec-option
    prompt: Pick your poison
    options: pnpm, yarn, npm, none
    option-pnpm: pnpm i
    option-yarn: yarn
    option-npm: npm i
  -
    name: Set project name
    type: replace
    prompt: So what are we makin today?
    to_replace: <<project_name>>
    files: package.json, **/*.ts

error_message: "LOL this shit broke already!"

success_message: "Looks like this setup went smoother than it did infront of my crush! ✨ Enjoy"
```
</details>

### Messages

You can have 3 types of messages:
1. `welcome_message`: This shows up when the repo is cloned and before the actions have run
2. `error_message`: This shows if there was an error in one of the actions
3. `success_message`: This shows up if the actions run successfully

### Actions

There can be an actions array to define what to do after repo has been cloned
The following actions are present currently:

- `exec`: Execute a command
    ```yaml
    actions:
      -
        name: Run a command
        type: exec
        # Command to run, will run in the project dir
        run: echo Hello world!
        # keep going even if this command fails (default: false)
        continue: true
    ```
- `replace`: Replace a string in files with user input
    ```yaml
    actions:
      -
        name: Set the project name
        type: replace
        # What user sees as the question
        prompt: Name of the project
        # The string to replace
        to_replace: <<project_name>>
        # The files to set the name in (default: none)
        files: **/*.*
    ```
- `delete`: Delete some files
    ```yaml
    actions:
      - 
        name: Deleting readme, prjkt.yaml, lock file(s)
        type: delete
        # Files or globe patterns to delete
        files: README.md, prjkt.yaml, *lock*
    ```
- `exec-option`: Execute command based on user's selection
    ```yaml
    actions:
      -
        name: Install dependencies
        type: exec-option
        # The message user sees
        prompt: Pick your poison
        # options the user can choose from
        options: pnpm, yarn, npm, none
        # option-[user choice] will be ran
        # if key is not found just continue
        option-pnpm: pnpm i
        option-yarn: yarn
        option-npm: npm i
    ```
