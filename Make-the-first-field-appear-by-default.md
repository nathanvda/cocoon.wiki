By default the gem doesn't show a field to the user. It shows a button, which the user has to click: _(ex. 'Add Task')_ to make the field to appear.

If you want an initial field to appear by default, you need to create an object for the child _(ex. 'Task')_ in the parent controller _(ex. 'Project')_:

Example controller action:
    def new
      @project = Project.new
      @project.tasks.build
    end

Nothing needs to be changed in the form or partial.