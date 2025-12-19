# Requirements

roby supports Python 3.9

roby has been designed to be as flexible as possible. However, there are some requirements needed for the use of the tool:
1. Alterations must be expressible as input modification between a minimum and a maximum threshold.
2. The model to be tested must be in the Keras format.
3. Only ANNs used for classification are supported by roby.
4. Input data must be representable using `np.ndarray`.

# Installation

roby can be installed using the pip package-management system with
`pip install roby`
or
`pip3 install roby`
depending on the version installed.