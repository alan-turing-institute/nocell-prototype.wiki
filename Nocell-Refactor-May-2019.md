% Notes on the Great Nocell Refactor of 14 May 2019

1. We have decided that all working branches will be merged into the `develop`
   branch, except the `feature/cambridge-demo` branch, which will be left as a
   long-lived branch that no-one works on.

2. We have DELETED the following branches on GitHub:

   - `feature/prob`
   - `feature/annotation`
   - `feature/to-stack`
   - `feature/sheet`
   - `feature/bounded-depth`
   - `feature/end-to-end-examples`
   - `feature/stack-rules`
   - `feature/example/tutorial`
   - `feature/stack-lang`
   - `feature/openformula`
   - `feature/builtins`
   - `feature/grid-eval`
   - `fix/prod`
   - `fix/datum`
   - `fix/cell-range-extent`
   - `fix/builtins`
   - `test/examples`
   - `stan-example`
   - `stack-lang`
   - `refs-as-values`

   To "pull" these deletions, use
   
        git pull --prune
            
   although note that this will not delete local branches. To delete a local
   branch use `git branch --delete` (or `git branch --delete --force` if your
   local branch hasn't been merged but your happy that changes are in
   `develop`.)

3. Ideally, we would delete all other branches. We may well not do this just in
   case. The remaining branches are:
   
   - `master`
   - `develop`
   - `feature/demo-cambridge`
   - `lib-structure`
   
4. Perhaps we should have made a _tag_ to indicate the Cambridge demo, but we
   didn't.
   
5. So, from now on, please branch off `develop` for future work.

IMPORTANT: Don't merge any of the existing branches into `develop`!

6. The new directory structure is as follows. Nocell is now a single-collection
   package. 

        /nocell
        ├── SOME TEXT FILES
        ├── info.rkt                       -- declares this package
        ├── main.rkt                       -- re-provides everything
        ├── nocell.rkt, cell.rkt, grid.rkt -- re-provides selected modules from
        │                                     private/grid, etc
        ├── private/cell, ...              -- where the actual code goes
        ├── scribblings                    -- documentation
        ├── doc                            -- generated documentation
        ├── OTHER STUFF

7. Possibly, `main.rkt` should just re-provide `nocell` (the language). 

8. NOTE: The Cambridge poster has gone; it's on the `feature/demo-cambridge`
   branch.
   
9. Need to decided where to put notes on theory. Possibly in a different repo?

10. OTHER STUFF may need to be cleared out
