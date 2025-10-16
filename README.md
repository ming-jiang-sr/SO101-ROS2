# SO101-ROS2

## Overview

SO101-ROS2 is a personal, weekend project that adapts the ROS2 control package for SO101 robot arms. It demonstrates how to bring SO101 hardware into the ROS2 ecosystem, leveraging tools like RViz and MoveIt for visualization and control. The repository is intended for those exploring robotics with ROS2 or integrating vision-language models into their robot projects.

## Project Story

After purchasing SO101 robot arms (which shipped with LeRobot Python control and VLA training code), I wanted to use them with ROS2 for broader compatibility and more powerful tools. Rather than reinventing the wheel, I discovered [ros2_so_arm100](https://github.com/JafarAbdi/ros2_so_arm100) by [JafarAbdi](https://github.com/JafarAbdi), and adapted its code for the SO101. The control package now works for SO101—RViz and MoveIt can drive the arm.

In parallel, I have been working with vision-language models (VLMs) such as SmolVLA. My [Hugging Face profile](https://huggingface.co/MingPlusPlus) showcases my experience generating video training data, tuning the SmolVLA model on Google Colab, and experimenting with AI-driven robotics workflows. I plan to eventually wrap the SmolVLA model as a ROS2 node, but this is future work.

## About the ros2_so_arm100 Module

This project adapts the ROS2 control package originally developed for the SO Arm 100, by [JafarAbdi](https://github.com/JafarAbdi), to support SO101 robot arms.  
To manage this adaptation, I maintain a development fork in [@ming-jiang-sr/ros2_so_arm100](https://github.com/ming-jiang-sr/ros2_so_arm100), where all changes specific to SO101 are made.

In this SO101-ROS2 repository, the `ros2_so_arm100` module is included as a virtual module for compatibility and integration purposes—it is not the location where development occurs.  
This approach helps keep adaptation work modular and the SO101-ROS2 package clean.

**Sync Policy:**  
The `ros2_so_arm100` module in this repository is regularly synchronized (by merge) with the active development fork at [@ming-jiang-sr/ros2_so_arm100](https://github.com/ming-jiang-sr/ros2_so_arm100). All updates are made in the fork, then merged here for integration and release. This ensures SO101-ROS2 always contains the latest stable adaptation for SO101 hardware.

This modular approach separates the core SO101-specific development (in the fork) from the higher-level integration, demos, and ROS2 ecosystem packaging (here). It keeps the project organized and maintainable.

If you are interested in the specific changes made to adapt for SO101, please refer to the [@ming-jiang-sr/ros2_so_arm100](https://github.com/ming-jiang-sr/ros2_so_arm100) repository.

## Features

- ROS2 control support for SO101 robot arms
- Integration with RViz and MoveIt for visualization and planning
- Based on/adapted from [ros2_so_arm100](https://github.com/JafarAbdi/ros2_so_arm100)
- Demonstrates practical experience with VLMs, video data generation, and model tuning (see [my Hugging Face](https://huggingface.co/MingPlusPlus))

## Status

- Core functionality: You can launch RViz and MoveIt to control the SO101 arm.
- Future: Plan to add a SmolVLA (vision-language) ROS2 node.

## Getting Started

Setup and usage instructions will be added later.

If you have experience with ROS2 and robotics development, you may be able to adapt the package using standard ROS2 workspace workflows. Contributions, feedback, and testing are welcome!

## Credits

- Adapted from [ros2_so_arm100](https://github.com/JafarAbdi/ros2_so_arm100) by [JafarAbdi](https://github.com/JafarAbdi)
- Original SO101 LeRobot and VLA tools

## Future Plans

- Add a ROS2 node for SmolVLA vision-language model
- More sample applications and tutorials

## License

See [LICENSE](LICENSE) for details.

---

For questions, suggestions, or contributions, feel free to open an issue or pull request.
