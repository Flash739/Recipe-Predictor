# AIG-Recipe Model

This repository contains the implementation of a Graph Neural Network (GNN) model for processing And-Inverter Graphs (AIGs) with synthesis recipes to predict circuit metrics like delay and area.

## Architecture

The model architecture consists of two main components:
1. **AIG Processing Path**: Converts AIG from .bench files into graph structures, processes them through node embedding networks and self-attention layers.
2. **Recipe Processing Path**: Processes synthesis recipes through FC layers to generate recipe embeddings.

These components are combined and processed through graph-based regression layers to predict circuit metrics.

## Installation

1. Clone the repository:
