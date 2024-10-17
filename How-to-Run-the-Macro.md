## Running the Project

1. **Open the Word Document**: Make sure the Word document where you want to process LaTeX equations is open.

2. **Run the Macro**:
   - Navigate to the **Developer** tab in the Word ribbon.
   - Click on **Macros**.
   - Select `MainSequence` from the list of available macros.
   - Click **Run**.

   The macro will then execute and process all LaTeX equations in the document.

3. **Processed Output**: The equations in your document will be replaced with properly formatted Word equations, using OMath.

---

## How It Works

### Step-by-Step Workflow

1. **Text Normalization**: 
   - The macro clears formatting in the document to ensure consistent styling. This step ensures no hidden formatting issues arise when inserting equations.

2. **Sending LaTeX to Python**:
   - The LaTeX equations in the document are extracted and sent to the Python script for processing.
   - The Python script uses the `pylatexenc` library to parse LaTeX code and convert symbols and formatting into Word-compatible text.

3. **Processing LaTeX**:
   - Python processes symbols like `\cdot`, `\pm`, and `\times`, converting them to their Unicode equivalents.
   - Fractions are handled by preserving the LaTeX `\frac` structure for up-down fraction formatting.

4. **Inserting Equations Back**:
   - After processing, the equations are inserted back into the Word document using the **OMath** functionality to create professional-looking equations.

5. **Professional Format**:
   - The macro converts all equations to "Professional" format, ensuring they look consistent and well-styled throughout the document.

---

## Troubleshooting
If you encounter any issues:
- Ensure that all file paths in the VBA and Python scripts are correct.
- Check that the required Python libraries are installed correctly (`pylatexenc`, `python-docx`).
- Use the built-in **logging** to check for errors in the Python processing.
