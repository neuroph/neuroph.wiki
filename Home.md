Welcome to the neuroph wiki!

Community contributed content is expected here

Use Neuroph to design and train artificial neural networks using Java. You can build models using its drag-and-drop GUI (Neuroph Studio) or programmatically by importing the framework's `.jar` files into your Java IDE (e.g., Eclipse, IntelliJ, NetBeans). 

### Method 1: Using Neuroph Studio (GUI)
Neuroph Studio provides a visual workspace to build networks without writing code.
1. **Create a Project:** Open Neuroph Studio, go to **File > New Project**, select **Neuroph Project**, and click **Next** to define your project name.
2. **Create a Neural Network:** Right-click your project, select **New File**, choose the network type (e.g., Perceptron, Multi-Layer Perceptron), and define your layer sizes.
3. **Load a Training Set:** Right-click your network, select **Create Training Set**, and enter your input/output patterns (or import a `.txt` dataset file).
4. **Train and Test:** Select your training set, click the **Train** button to set your learning parameters, and hit **Start**. Test the trained network under the **Test Panel**.
5. **Export:** Export your finalized network to use in your applications via **File > Save**, which will generate a serialized `.nnet` file.

---

### Method 2: Programmatic Usage in Java
You can integrate the `.jar` library into your code to programmatically load and train networks.
1. **Add Dependencies:** Download the library from [Neuroph SourceForge](https://sourceforge.net) and add the `.jar` files to your project’s build path or dependencies.
2. **Build and Train a Network Programmatically:**
```java
import org.neuroph.core.NeuralNetwork;
import org.neuroph.nnet.MultiLayerPerceptron;
import org.neuroph.core.data.DataSet;
import org.neuroph.core.data.DataSetRow;

// 1. Create a Multi-layer Perceptron (Inputs, Hidden Layers, Outputs)
NeuralNetwork neuralNetwork = new MultiLayerPerceptron(2, 4, 1);

// 2. Create a Training Set (e.g., for an XOR function)
DataSet trainingSet = new DataSet(2, 1);
trainingSet.addRow(new DataSetRow(new double[]{0, 0}, new double[]{0}));
trainingSet.addRow(new DataSetRow(new double[]{0, 1}, new double[]{1}));
trainingSet.addRow(new DataSetRow(new double[]{1, 0}, new double[]{1}));
trainingSet.addRow(new DataSetRow(new double[]{1, 1}, new double[]{0}));

// 3. Train the network and save
neuralNetwork.learn(trainingSet);
neuralNetwork.save("xor_neural_net.nnet");
```
3. **Load and Use the Trained Network:**
```java
// Load the saved network to make predictions
NeuralNetwork loadedNetwork = NeuralNetwork.createFromFile("xor_neural_net.nnet");
loadedNetwork.setInput(1.0, 0.0);
loadedNetwork.calculate();
double[] output = loadedNetwork.getOutput();
System.out.println("Output: " + output);
```

💡 For more in-depth examples on specialized features like Image Recognition or Text recognition, review the official tutorials on [Neuroph SourceForge Tutorials](https://sourceforge.net).
