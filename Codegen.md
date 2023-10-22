# Codegen

## Codegen bug fix
The project is running ``tanstack/react-query V5`` which is the version compatible with our current version of Next. However, the latest version of ``graphql-codegen/typescript-react-query`` is not compatible with the version of ``tanstack/react-query`` that we are running. Thus, we had to patch the ``graphql-codegen/typescript-react-query 5.0.0`` package to make it work with our project.

The issue comes from the ``node_modules\@graphql-codegen\typescript-react-query\cjs\fetcher-custom-mapper.js`` file, at ``generateQueryHook @ Line 56`` and ``generateMutationHook @ Line 80``. The templates to be generated are passing ``mutationKey`` and ``mutationFn`` as arguments whereas React Query expects an object containing these variables to be passed as an argument. 

We fixed this issue by using ``patch-package v8.0.0`` and changing the templates in ``graphql-codegen\typescript-react-query`` to pass ``mutationKey`` and ``mutationFn`` as variables inside an object. 

These changes are applied after running ``npm install`` and the generated patch is pushed to the Github repo.

