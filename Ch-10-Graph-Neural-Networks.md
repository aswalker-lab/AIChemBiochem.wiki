# Graphs
Graphs are objects that consist of a set of vertices (also called nodes) and edges. Edges connect pairs of vertices. Vertices and edges can each be associated with features that encode information about the vertex or edge. There are multiple types of data relevant to chemistry and biochemistry that graphs can represent. These include:
- Molecules - vertices are atoms and edges are bonds or atoms that are close in space. Vertex features will include things like atomic number, formal charge, aromaticity, hybridization, and chirality. Edge features will include things like bond order, conjugation, aromaticity, ring membership, and could also include distances if 3D structures are used to construct the GNN.
- Proteins - vertices are amino acids (usually represented by just the alpha-carbon) and edges are amino acids that are close together in the folded protein. Vertex features will include things like amino acid identity/properties, secondary structure, and solvent accessibility. Edge features include things like distance and could also include information about the relative orientations of the amino acids.
- Signaling or protein/gene interaction networks - vertices are proteins or genes and edges indicate a signaling relationship between them or sometimes direct interaction or regulatory interactions depending on the type of network. Sometimes these networks also include non-protein biomolecule (e.g. RNAs) or small molecules.
# Graph neural networks
# Example code
These examples show you how to create your own GNN in pytorch: <br/>
Chemistry example: https://colab.research.google.com/github/aswalker-lab/AIChemBiochem/blob/main/10_Graph_neural_networks/Chemistry_pytorch_GNNs.ipynb
<br/>
Biochemistry example: https://colab.research.google.com/github/aswalker-lab/AIChemBiochem/blob/main/10_Graph_neural_networks/Biochemistry_pytorch_GNN.ipynb