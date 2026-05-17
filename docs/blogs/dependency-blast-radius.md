# Dependency blast radius

One of the reasons why Python, Linux, & NodeJS are incredibly popular is the fact that they have a massive developer community and rich ecosystem of libraries. These libraries are undoubtedly extremely useful to quickly build projects and avoid re-implementing things. The libraries depend on each other creating a dense dependency graph. 

If you are a bad actor and want to compromise several projects, you can leverage this to your advantage. Instead of attacking one or two projects, if you find a common dependency, you can attack many projects at the same time. 

For example, the litellm package that was compromized effected many projects that were depending on it.

```py
import random

print(random.randint(1, 10))
```

1. Test 1
2. Test 2
3. Test 3