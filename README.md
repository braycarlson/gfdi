# gfdi

<p align="center">
    <em>A tool to copy FIT files from a Garmin watch.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="build.zig"><img alt="platform" src="https://img.shields.io/badge/platform-windows%20%7C%20linux-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="examples"><strong>Examples</strong></a>
</p>

<br>

gfdi implements Garmin's GFDI protocol and copies the files directly from the watch over Bluetooth LE. An activity is normally synchronized to Garmin Connect before it can be downloaded. The tool does not require any Garmin software. If the connection is lost, it reconnects and resumes the transfer.
