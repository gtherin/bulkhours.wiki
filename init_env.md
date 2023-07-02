
bulkhours.init_env(email="dave.gahan@bulkhours.org")


```python
def init_env(packages=None, **kwargs):
    """
    Initialize the environment for the notebook
    email: email of the student
    from_scratch: if True, local variables is reinitialized
    packages:= to install packages from pip or apt-get
    database: database to use

    """
    config = firebase.init_database(kwargs)

    info = init_prems(config)
    start_time = time.time()

    if packages is not None and "BLK_PACKAGES_STATUS" not in os.environ:
        installer.install_dependencies(packages, start_time)
        os.environ["BLK_PACKAGES_STATUS"] = f"INITIALIZED"

    colors.set_plt_style()
    version = open(tools.abspath("bulkhours/__version__.py")).readlines()[0].split('"')[1]

    einfo = f", ⚠️\x1b[31m\x1b[41m\x1b[37m in admin/teacher🎓 mode\x1b[0m⚠️" if tools.is_admin(config=config) else ""
    print(f"Import BULK Helper cOURSe (\x1b[0m\x1b[36mversion='{version}'\x1b[0m🚀'{einfo}):", end="")
    if "bkloud" not in config["database"]:
        print(
            f"⚠️\x1b[31mDatabase is local (security_level={config['security_level']}). Export your config file if you need persistency.\x1b[0m⚠️",
            end="",
        )
    print("\n" + info)

    contexts.generate_empty_context("student")
    contexts.generate_empty_context("teacher")
    os.environ["BLK_GLOBAL_STATUS"] = f"INITIALIZED"

```
