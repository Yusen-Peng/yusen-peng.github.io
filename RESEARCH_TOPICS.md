# Research Topics Feature

This document explains how to use the research topics feature for papers in your bibliography.

## Overview

The research topics feature allows you to tag each paper in your `papers.bib` file with one or more research topics. These topics are then displayed as styled badges on your publications page.

## Usage

### Adding Research Topics to a Paper

To add research topics to a paper, simply add a `research_topics` field to the BibTeX entry. Multiple topics should be separated by commas.

#### Example:

```bibtex
@article{your-paper-key,
  title={Your Paper Title},
  author={Your Name and Others},
  journal={Journal Name},
  year={2024},
  research_topics={Computer Vision, Machine Learning, Neural Networks},
  abstract={Your abstract here...},
  ...
}
```

### Multiple Topics

You can specify as many topics as you like. Each topic will be displayed as a separate badge. Topics are separated by commas, and whitespace around the commas is automatically handled:

```bibtex
research_topics={Topic1, Topic2, Topic3, Topic4}
```

### Optional Field

The `research_topics` field is completely optional. Papers without this field will display normally without any topic badges.

## Display

Research topic badges appear on the publications page, displayed between the publication date/venue information and the action buttons (Abstract, PDF, Code, etc.).

### Styling

The badges are styled with:
- Rounded corners (pill-shaped)
- Light background color using your site's theme color
- Text color matching your site's theme
- Proper spacing and responsive layout

The styling automatically respects your site's light and dark mode themes.

## Examples from Your Bibliography

### CE-Bench Paper:
```bibtex
@article{CE-Bench,
  title={CE-Bench: Towards a Reliable Contrastive Evaluation Benchmark of Interpretability of Sparse Autoencoders},
  ...
  research_topics={Interpretability, Sparse Autoencoders, Benchmarking},
  ...
}
```

### CascadeFormer Paper:
```bibtex
@article{CascadeFormer,
  title={CascadeFormer: A Family of Two-stage Cascading Transformers for Skeleton-based Human Action Recognition},
  ...
  research_topics={Computer Vision, Action Recognition, Transformers},
  ...
}
```

### VLVLM Paper:
```bibtex
@article{drip,
  title={Learning Variable Length Visual Tokens for Efficient Vision Language Models},
  ...
  research_topics={Vision-Language Models, Efficiency, Token Compression},
  ...
}
```

## Implementation Details

### Configuration (`_config.yml`)
The `research_topics` field has been added to the `filtered_bibtex_keywords` list to prevent it from appearing in the raw BibTeX output.

### Layout (`_layouts/bib.liquid`)
The research topics are rendered using a Liquid loop that:
1. Checks if the paper has `research_topics` defined
2. Splits the topics string by commas
3. Renders each topic as a separate badge

### Styling (`_sass/_base.scss`)
CSS classes `research-topics` and `research-topic-badge` provide:
- Flexbox layout for responsive badge arrangement
- Theme-aware coloring
- Proper spacing and typography

## Tips

1. **Keep topics concise**: Shorter topic names work better visually
2. **Use consistent terminology**: Try to use the same topic names across papers (e.g., "Machine Learning" vs "ML")
3. **Don't overload**: While you can add many topics, 2-5 topics per paper is usually optimal for readability
4. **Be specific**: Use topics that best describe the paper's main contributions

## Editing Your Bibliography

To add or modify research topics:

1. Open `_bibliography/papers.bib`
2. Find the paper you want to edit
3. Add or modify the `research_topics` line
4. Save the file
5. Rebuild your Jekyll site (`bundle exec jekyll build`)

That's it! Your changes will appear on the publications page.
