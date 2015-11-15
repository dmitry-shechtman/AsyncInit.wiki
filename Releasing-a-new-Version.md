0. Make sure the assembly version is updated.
1. Make sure the version is [documented](Adding a new version to Documentation) with the right date and changelist.
2. Make sure the nuspec has the right version, release notes, and dependency versions.
3. Build bin in Release.
4. Check connection.
5. Build doc with 0 warnings (TODO Add build step).
6. cd LIBRARY\\NuGet (TODO Add build step)
7. .\\nuget pack -BasePath ..\\.. -Verbosity detailed
8. .\\nuget push LIBRARY.X.Y.Z.nupkg
9. cd ..\\asyncinit.github.io\\LIBRARY
10. [Publish the Documentation](Publishing the documentation).