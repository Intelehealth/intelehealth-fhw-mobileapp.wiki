1. The root node and the file name must match exactly. This includes spaces and punctuation.
1. All nodes should have only the text inside it. Even an extra space with the attributes will make a difference.
1. The 1st level nodes should be questions, followed by answers. The pattern is always questions, answers, questions, answers, etc.
1. If a node does not have a language attribute, then the text of the node is used as it's language. 
1. Language should be done so that a sentence is built. In other words, the question node should start the sentence, and the answer choices should end that sentence. If there are more levels of questions, they should either continue the sentence, or start new sentences.
1. Associated symptoms must match to the root node of the associated map. For example, is Coughing is associated with Chest Pain, when using the associated-complaint attribute, the value must exactly match the name of the Coughing mindmap.