<html><body>
<!--StartFragment--><html><head></head><body><h1><span>Development Guide</span></h1><p><span>This guide explains how to set up and build Resume Rewind.</span></p><h2><span>Requirements</span></h2><ul><li><p><span>Git</span></p></li><li><p><span>.NET 10 SDK</span></p></li><li><p><span>Visual Studio, Visual Studio Code, or another C# editor</span></p></li></ul><h2><span>Clone the Repository</span></h2><p><span>Open PowerShell and run:</span></p><pre><code><span>git clone https://github.com/byteseekersocial/Resume-Rewind.git
cd Resume-Rewind</span></code></pre><h2><span>Branches</span></h2>
Branch | Purpose
-- | --
testing | Active development and testing
latest | Stable releases

<p><span>New features and fixes should be developed and tested on </span><code><span>testing</span></code><span> before being promoted to </span><code><span>latest</span></code><span>.</span></p><h2><span>Build the Plugin</span></h2><p><span>From the repository root, run:</span></p><pre><code><span>dotnet build .\Jellyfin.Plugin.Template\Jellyfin.Plugin.Template.csproj -c Release</span></code></pre><p><span>The compiled files will be located in:</span></p><pre><code><span>Jellyfin.Plugin.Template/bin/Release/net10.0/</span></code></pre><h2><span>Contributing</span></h2><ol start="1"><li><p><span>Check existing issues before starting work.</span></p></li><li><p><span>Create a branch for your changes.</span></p></li><li><p><span>Make your changes.</span></p></li><li><p><span>Build the project and verify that it succeeds.</span></p></li><li><p><span>Test your changes with Jellyfin.</span></p></li><li><p><span>Submit a pull request.</span></p></li></ol><p><span>Bug reports, feature requests, documentation improvements, and additional client testing are welcome.</span></p><p><span>See </span><a><span>Creating a Release</span></a><span> for release instructions.</span></p></body></html><!--EndFragment-->
</body>
</html>