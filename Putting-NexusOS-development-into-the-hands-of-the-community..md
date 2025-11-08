# Reasons

Development of NexusOS has been stopped by the developer for several reasons:

1. Time Efficiency - Developing in C# is faster and easier than in Python, making it the primary focus moving forward. Python version updates will be community-maintained only.
2. Accessibility - Not everyone has Python installed. Rewriting NexusOS in C# provides a self-contained .exe that only requires .NET runtime, making it more user-friendly.
3. Maintenance Burden - As a solo developer, it's physically impossible to maintain and update two separate versions simultaneously.

# Future of NexusOS

As mentioned, NexusOS will now be updated exclusively by the community. This means you may find multiple repositories with different versions of this project, and you're encouraged to develop your own forks.

## Contributing Your Version

If you'd like to share your community modification, send a .zip or .7z archive to timofey202419@outlook.com and it will be added to this repository as:

    NexusOS-X.X.X-cm (community version)

    NexusOS-X.X.X-cm_rc-X (release candidate)

    Or with a custom codename like NexusOS-X.X.X-Siberian_Bear

## Archive Structure

Please package two versions when possible:

NexusOS-X.X.X-codename/  
├── NexusOS-X.X.X-codename-Windows/  
└── NexusOS-X.X.X-codename-Linux/

**Note**: Please ensure your submission includes clear documentation of changes and any new features.