This is a tool for classifying, tagging, analyzing and visualizing news articles about internal displacement. The aim is to build a tool that can populate a database with displacement events from online news articles, which can be both classified by a machine, and then verified and analyzed by a human.

## Resources
- [Link to IDMC Challenge Page](https://unite.un.org/ideas/content/idetect)
- [[Tutorials|Tutorials]]
- [[Methodology|Methodology]]

## Requirements

The core scraping and processing functionality is written using Python 3.

For Natural Language Processing, we are using the [Spacy](https://spacy.io/) library. In addition to installing the library, this also requires a language model to be downloaded (approx. 1GB of data).

### Running in Docker

You can run everything as you're accustomed to by installing dependencies locally, but another option is to run in a Docker container. That way, all of the dependencies will be installed in a controlled, reproducible way.

1. Install Docker: https://www.docker.com/products/overview
2. Build the docker container (unfortunately, this will take a while):

```
docker build -t internal-displacement .
```

Run the container. By default, this starts a jupyter notebook server:
```
docker run -it --rm -p 8888:8888 -v $PWD:/project internal-displacement
```

Change the first 8888 to another port, if you're already running something there.

You can also run the unit tests with:

```
docker run --rm internal-displacement nosetests
```

## Getting Started

For using, working with and contributing to article processing you should fork the `interpreter` branch and work locally from that.