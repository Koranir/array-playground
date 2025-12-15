# Array Playground 🔢

A simple, interactive JavaScript application for visualizing and manipulating integer arrays. Perfect for learning array operations, algorithm visualization, or just playing around with data structures.

## Features

- **Visual Array Display**: See your array elements as interactive boxes
- **Click to Edit**: Click any element to change its value
- **Drag & Drop Swapping**: Drag elements onto each other to swap positions
- **Dynamic Resizing**: Change the array length on the fly
- **Swap Counter**: Track the number of swaps performed with reset functionality
- **Quick Actions**: Randomize values, shuffle positions, reverse order, reset, or clear the entire array

## How to Use

1. **Open the Application**: Open `index.html` in any modern web browser
2. **Set Array Length**: Use the length input and click "Resize" to create your array
3. **Edit Values**: Click on any blue box to edit the number inside
4. **Swap Elements**: Click and drag one element onto another to swap their positions
5. **Monitor Swaps**: Watch the swap counter to see how many swaps you've performed
6. **Use Quick Actions**:
   - **Randomize Values**: Fill the array with random numbers (0-100)
   - **Shuffle Array**: Randomly rearrange the existing elements
   - **Reverse Array**: Flip the order of all elements
   - **Reset to 0,1,2...**: Set array to sequential numbers starting from 0
   - **Clear Array**: Remove all elements
   - **Reset Counter**: Reset the swap counter back to 0

## Getting Started

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start with the default array or create your own!

## Technical Details

- **Pure JavaScript**: No external dependencies required
- **Responsive Design**: Works on desktop and mobile devices
- **Modern Browser Support**: Uses HTML5 drag and drop API
- **Visual Feedback**: Hover effects and animations for better UX

## Browser Compatibility

Works in all modern browsers including:
- Chrome 4+
- Firefox 3.5+
- Safari 6+
- Edge 12+

## File Structure

```
array_playground/
├── index.html          # Main application file (HTML, CSS, and JavaScript)
└── README.md          # This file
```

## Example Use Cases

- **Algorithm Visualization**: Manually step through sorting algorithms and track efficiency
- **Data Structure Learning**: Understand how arrays work
- **Quick Prototyping**: Test array manipulation ideas
- **Educational Tool**: Demonstrate array concepts to students
- **Testing Permutations**: Use shuffle to test different arrangements
- **Performance Analysis**: Compare the efficiency of different sorting approaches

## Difference Between Randomize and Shuffle

- **Randomize Values**: Changes the numbers inside the array elements (generates new random values 0-100)
- **Shuffle Array**: Keeps the same numbers but rearranges their positions (permutes the existing elements)
- **Reverse Array**: Keeps the same numbers but flips their order (first becomes last, last becomes first)

## Swap Counter

The swap counter tracks every swap operation performed, including:
- Manual drag-and-drop swaps between elements
- Swaps performed during shuffle operations
- Provides insight into algorithm efficiency and complexity

Use the "Reset Counter" button to start fresh when testing different approaches.

Enjoy playing with arrays! 🎉