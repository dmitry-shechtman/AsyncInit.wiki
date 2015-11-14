1. [Add the version to Documentation](Adding a new version to Documentation).
2. Update the nuspec.
3. Build bin in Release.
4. Check connection.
5. Build doc with 0 warnings (TODO Add build step).
6. cd LIBRARY\\NuGet (TODO Add build step)
7. .\\nuget pack -BasePath ..\\.. -Verbosity detailed
8. .\\nuget push LIBRARY.X.Y.Z.nupkg
9. cd ..\\asyncinit.github.io\\LIBRARY
10. [Publish the Documentation](Publishing the documentation).