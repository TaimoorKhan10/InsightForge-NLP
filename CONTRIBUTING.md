# Contributing to InsightForge-NLP

Thank you for considering contributing to InsightForge-NLP! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)

## Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Welcome newcomers and help them learn

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/InsightForge-NLP.git`
3. Add the upstream remote: `git remote add upstream https://github.com/TaimoorKhan10/InsightForge-NLP.git`
4. Create a branch: `git checkout -b feature/amazing-feature`

## Development Setup

### Prerequisites

- Python 3.8+
- pip or conda
- Git

### Installation

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install pre-commit black flake8 isort mypy pytest-cov

# Install pre-commit hooks
pre-commit install
```

## Pull Request Process

1. **Create a descriptive branch name**
   - `feature/add-new-model` 
   - `fix/sentiment-analysis-bug`
   - `docs/update-readme`

2. **Make your changes**
   - Follow coding standards
   - Write tests for new features
   - Update documentation as needed

3. **Run tests and linting**
   ```bash
   # Run all tests
   pytest tests/ -v
   
   # Run linting
   flake8 .
   black --check .
   isort --check-only .
   
   # Type checking
   mypy app/
   ```

4. **Commit your changes**
   - Use clear, descriptive commit messages
   - Reference issues when applicable
   - Sign off on commits (optional but encouraged)

5. **Push and create PR**
   ```bash
   git push origin feature/amazing-feature
   ```
   
6. **Submit Pull Request**
   - Fill out the PR template
   - Link related issues
   - Wait for CI checks to pass
   - Respond to reviewer feedback

## Coding Standards

### Python Style Guide

- Follow [PEP 8](https://pep8.org/) style guidelines
- Use [Black](https://black.readthedocs.io/) for code formatting
- Use [isort](https://pycqa.github.io/isort/) for import sorting
- Maximum line length: 100 characters
- Use type hints for function signatures

### Code Organization

```python
# Standard library imports first
import os
import sys
from typing import List, Dict

# Third-party imports
import numpy as np
from transformers import AutoModel

# Local application imports
from app.common.config import Config
from app.sentiment_analysis.analyzer import SentimentAnalyzer
```

### Documentation

- Use docstrings for all public functions, classes, and modules
- Follow Google-style docstrings:
```python
def analyze_sentiment(text: str, language: str = 'en') -> Dict:
    """
    Analyze the sentiment of the given text.
    
    Args:
        text: Text to analyze
        language: Language code (defaults to 'en')
        
    Returns:
        Dictionary containing sentiment analysis results
        
    Raises:
        ValueError: If text is empty
    """
    pass
```

## Testing

### Writing Tests

- Write unit tests for all new features
- Use pytest framework
- Follow AAA pattern (Arrange, Act, Assert)
- Aim for high test coverage (>80%)

Example test:
```python
def test_sentiment_positive():
    """Test that positive text returns positive sentiment."""
    # Arrange
    analyzer = SentimentAnalyzer()
    text = "I love this product!"
    
    # Act
    result = analyzer.analyze(text)
    
    # Assert
    assert result['sentiment'] == 'positive'
    assert result['score'] > 0.5
    assert result['confidence'] > 0.7
```

### Running Tests

```bash
# Run all tests
pytest tests/ -v

# Run specific test file
pytest tests/test_sentiment_analyzer.py -v

# Run with coverage
pytest tests/ -v --cov=app --cov-report=html

# Run specific test
pytest tests/test_api.py::TestAPI::test_health_check -v
```

## Documentation

### Updating README

- Keep installation instructions up to date
- Include usage examples
- Update API documentation if endpoints change

### Code Comments

- Explain WHY, not WHAT
- Document complex algorithms
- Note any performance considerations

## Questions?

Feel free to open an issue for questions or discussions about contributing.

Thank you for contributing to InsightForge-NLP! 🎉
