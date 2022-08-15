Running the code included in appendix produces the following image:

![open_source_inner_deps](https://user-images.githubusercontent.com/1906276/184706209-0e4f4d1d-4fe3-4b35-b6af-0e3fd55ce318.svg)
[download pdf](https://github.com/i2mint/i2mint/files/9339459/i2mint_and_otosense_all_open_source_inner_deps.pdf)


# Appendix: Code to analyze dependencies and generate graph

```python
from pathlib import PosixPath
import plcstream2py  # example of i2mint/s2p
import unbox  # example of i2mint/dols
import oui  # example of otosense
import dol  # example of i2mint
from dol import filt_iter
from dol.filesys import FileCollection
import re


def generate_name_and_setupcfg_path(*roots):
    def setupcfg_filt(x): return x.endswith('setup.cfg')
    for root in roots:
        s = filt_iter(FileCollection(str(root), max_levels=1),
                      filt=setupcfg_filt)
        for x in s:
            yield PosixPath(x).parent.name, x


def generate_name_and_cfg_deps(*roots, include_dep_version=False):
    from unbox import module_requirements_according_to_setupcfg
    def only_name(x): return re.compile('[\w-]+').match(x).group(0)
    for name, p in generate_name_and_setupcfg_path(*roots):
        deps = module_requirements_according_to_setupcfg(p)
        if not include_dep_version:
            deps = list(map(only_name, deps))
        yield name, deps


def names(*roots):
    from operator import itemgetter

    return set(map(itemgetter(0), generate_name_and_setupcfg_path(*roots)))


def name_and_deps(*roots, exclude_names=None, include_names=None):
    exclude_names = exclude_names or ()
    if isinstance(exclude_names, str):
        exclude_names = (exclude_names,)

    def name_is_included(name):
        return (not include_names) or name in include_names

    for name, d in generate_name_and_cfg_deps(*roots):
        if name not in exclude_names:
            d = list(filter(name_is_included, d))
            yield name, d

def pkg_and_deps_to_dot_gen(pkg_and_deps, include_no_deps=True):
    for name, d in pkg_and_deps:
        if len(d) > 0:
            yield f"{name} -> {', '.join(d)}"
        else:
            if include_no_deps:
                yield f'{name} [label="{name}"]'
            else:
                pass
```


```python

roots = dict(
    i2mint_root=PosixPath(dol.__file__).parent.parent.parent,
    otosense_root=PosixPath(oui.__file__).parent.parent.parent,
)
roots.update(
    dols_root=roots['i2mint_root'] / 'dols',
    s2p_root=roots['i2mint_root'] / 's2p',
)

# for name, d in generate_name_and_cfg_deps(*roots.values()):
#     print(f"{name}: {', '.join(d)}")

root_names = names(*roots.values())

pkg_and_deps = list(
    name_and_deps(
        *roots.values(),
        exclude_names=(
            'omisc', 'know', 'ooq', 'oplot', 'dexis', 'plunk',
            'qo', 'oui_notebook', 'odat', 'privates', 'pyckup', 'dacc', 'udos',
            'dashfront', 'toy'
        ),
        include_names=root_names)
)
pkg_and_deps = sorted(pkg_and_deps, key=lambda x: len(x[1]))
# print(*(f"{pkg:>20}: {', '.join(deps)}" for pkg, deps in pkg_and_deps), sep='\n')

from graphviz import Digraph

dot_str = "\n".join(pkg_and_deps_to_dot_gen(pkg_and_deps))
digraph = Digraph(body= dot_str.split('\n\r'))

digraph.render('open_source_inner_deps', format='pdf')
digraph.render('open_source_inner_deps', format='svg')

digraph

```

