Hand Physics Sandbox (2D)
This project is an interactive physics sandbox that uses MediaPipe hand tracking and OpenCV to let you manipulate virtual objects with your bare hands in front of a webcam. By pinching your fingers (thumb + index), you can grab, move, and throw objects like circles and boxes in a 2D physics world.

✨ Features
- Hand Tracking: Uses MediaPipe Hands (developers.google.com in Bing) to detect and track your hand landmarks in real time.
- Pinch Gesture Control: Grab objects by pinching your thumb and index finger together.
- Physics Simulation:
- Gravity, friction, and restitution (bounce).
- Circle–circle collision resolution.
- Wall boundaries with elastic bounce.
- Object Interaction:
- Smooth dragging when grabbed.
- Throwing objects with realistic velocity based on hand movement.
- Dynamic Scene:
- Press n to spawn a new object.
- Press r to reset the scene with fresh objects.
- Press q to quit.

🖥️ Requirements
- Python 3.8+
- OpenCV (pip install opencv-python)
- MediaPipe (pip install mediapipe)
- NumPy (pip install numpy)

🚀 How to Run
- Clone the repository or copy the script.
- Install dependencies:
pip install opencv-python mediapipe numpy
- Run the script:
python hand_physics_sandbox.py
- Allow webcam access. A window will open showing:
- Your hand skeleton.
- Interactive objects (circles and boxes).
- HUD with controls.

🎮 Controls
- Pinch (thumb + index) → Grab object.
- Release pinch → Drop or throw object.
- Keyboard shortcuts:
- n → Spawn new object.
- r → Reset scene.
- q → Quit program.

📦 Project Structure
- Hand Tracking: Detects landmarks and pinch gesture.
- Physics Engine: Gravity, friction, collisions, and boundary handling.
- Object Factory: Randomly generates circles and boxes with random colors and sizes.
- Interaction Logic: Grab, move, and throw mechanics.
- Rendering: Draws hand skeleton and objects on a clean canvas.

🔮 Future Improvements
- Add circle–box and box–box collision detection.
- Support for multiple hands.
- More object types (triangles, polygons).
- Enhanced physics realism (mass, angular momentum).
- UI for toggling physics parameters.
