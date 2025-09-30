# WPF Trial - Developer Profile Card

## Project Overview
This is a WPF (Windows Presentation Foundation) application created as part of an AI-assisted learning trial. The application demonstrates fundamental XAML concepts and WPF controls through a "Developer Profile Card" interface.

## Application Features
- **Grid-based layout** with responsive row sizing
- **Profile image** display with circular clipping
- **Editable text fields** for name and job title
- **Visual grouping** using Border elements
- **Professional styling** with modern color palette
- **Interactive button** with hover effects

## Technologies Used
- WPF (Windows Presentation Foundation)
- XAML for UI design
- C# for code-behind
- .NET 8.0

## Project Structure
```
├── MainWindow.xaml          # Main UI definition
├── MainWindow.xaml.cs       # Code-behind (minimal C#)
├── App.xaml                 # Application resources
├── App.xaml.cs              # Application startup
├── LEARNING_LOG.md          # Comprehensive learning documentation
├── profile.png              # Profile image (add your own)
└── DeveloperProfileCard.csproj
```

## XAML Concepts Demonstrated
1. **Grid Layout** - Rows, columns, and star sizing
2. **Image Control** - Resource management and clipping
3. **TextBlock vs TextBox** - Display text vs user input
4. **Border Element** - Visual grouping and styling
5. **StackPanel** - Vertical layout of elements
6. **Styling** - Colors, fonts, spacing, and margins
7. **ControlTemplate** - Custom button styling with hover effects

## Setup Instructions

### Prerequisites
- Visual Studio 2022 (or later)
- .NET 8.0 SDK (or .NET 6.0+)

### Running the Application
1. Clone this repository
2. Add a `profile.png` image file to the project root (or the image control will show empty)
3. Open `DeveloperProfileCard.csproj` in Visual Studio
4. Press `F5` or click "Start" to run the application

### Adding Your Profile Image
1. Right-click the project in Solution Explorer
2. Select **Add > Existing Item**
3. Choose your image file (name it `profile.png` or update the `Source` in XAML)
4. Select the image in Solution Explorer
5. In Properties, set **Build Action** to **Resource**

## Learning Documentation
The comprehensive learning journey for this project is documented in **LEARNING_LOG.md**, which includes:
- Initial thoughts and strategy
- Six detailed AI prompt/response pairs
- Implementation notes for each concept
- Reflection on the learning process
- Key insights and "aha" moments

## Color Palette
This application uses a professional "Modern Blue" color scheme:
- Primary Background: `#F0F4F8`
- Card Surface: `#FFFFFF`
- Primary Accent: `#3498DB`
- Hover State: `#2980B9`
- Text Primary: `#2C3E50`
- Text Secondary: `#7F8C8D`
- Borders: `#BDC3C7`

## Assignment Requirements Met
✅ Grid as main layout container  
✅ Image control with circular clipping  
✅ Multiple TextBlock controls for labels and static text  
✅ Two TextBox controls for user input (name and title)  
✅ Border elements for visual grouping  
✅ Styled Button with hover effects  
✅ Professional styling (backgrounds, fonts, colors)  
✅ Comprehensive LEARNING_LOG.md with 6+ prompt/response pairs  
✅ Git repository with .gitignore  

## Future Enhancements (Optional)
- Save profile data to a file
- Add more editable fields (email, phone, GitHub URL)
- Implement data binding with MVVM pattern
- Add animation effects
- Create multiple pages/views

## License
This is an educational project created for learning purposes.

## Contact
Created as part of the "AI Learning: The XAML Architect's Trial" assignment.

---

**Note:** This project emphasizes XAML learning over C# logic. The code-behind is minimal by design, with 95% of the work done in declarative XAML.
