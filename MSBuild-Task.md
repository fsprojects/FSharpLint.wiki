    <UsingTask AssemblyFile="C:\Users\matthewm\Documents\GitHub\FSharpLint\src\FSharpLint.MSBuildIntegration\bin\Release\FSharpLint.MSBuildIntegration.dll" TaskName="FSharpLintTask" />
    <Target Name="AfterBuild">
        <FSharpLintTask Project="$(MSBuildProjectFullPath)" />
    </Target>