The following is for developers working on Red Hat's Automation Hub Software-as-a-Service offering. If you want to learn more about this offering, `view the introduction <https://www.ansible.com/products/automation-hub>`_.

1. Build docker image

    .. code-block:: console

        $ ./compose build

2. Start database and redis services

    .. code-block:: console

        $ ./compose up -d postgres redis

3. Run migrations

    .. code-block:: console

        $ ./compose run --rm api manage migrate

4. Import initial data (via fixture)

    .. code-block:: console
   
         $ ./compose run --rm -e PULP_FIXTURE_DIRS='["/app/dev/automation-hub"]' \
         > api manage loaddata initial_data.json

5. Import initial data (manually)

6. Create superuser.

    Default username and password used for development environment is `admin` \ `admin`.

    .. code-block:: console

        $ ./compose run --rm api manage createsuperuser

    Example output:

    .. code-block:: text 

        Username: admin
        Email address: admin@example.com
        Password:
        Password (again):
        The password is too similar to the username.
        This password is too short. It must contain at least 8 characters.
        This password is too common.
        Bypass password validation and create user anyway? [y/N]: y
        Superuser created successfully.

7. Create `pulp_ansible` repository and distribution

    Open Django shell.

    .. code-block:: console

        $ ./compose run --rm api manage shell

    Execute the following code:

    .. code-block:: python console 

        >>> from pulp_ansible.app.models import AnsibleRepository, AnsibleDistribution
        >>> repo = AnsibleRepository.objects.create(name='automation-hub')
        >>> AnsibleDistribution.objects.create(name='automation-hub', base_path='automation-hub', repository=repo)
        <AnsibleDistribution: automation-hub>
        >>> # Press <CTRL+D> to exit.

8. Start services

    In background:

    .. code-block:: console

        $ ./compose up -d

    In foreground:

    .. code-block:: console

        $ ./compose up

Additional development adjustments
``````````````````````````````````

- Assign user to the `system:partner-engineers` group:

    through Django shell (`./compose run --rm api manage shell`), use the following commands

    .. code-block:: python console

        >>> from galaxy_ng.app.models.auth import User, Group
        >>> user = User.objects.get(username="ansible-insights")
        >>> pe_group = Group.objects.get(name="system:partner-engineers")
        >>> user.groups.add(pe_group)
        >>> user.save()
