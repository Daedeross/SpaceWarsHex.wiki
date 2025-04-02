This project is broken up into multiple separate directories and C# Projects (.csproj).

These are:

## SpaceWarsHex.Contract

Interfaces and Data Models

## SpaceWarsHex.Core

Core implementation of most gameplay elements

## SpaceWarsHex.Core.Tests

Unit tests for .Core

## SpaceWarsHex.Serialization

Routines for serializing and de-serializing data. May be removed or merged into .Core and Engine-specific code.

## SpaceWarsHex.Mocks

Mockups of various gameplay elements. For testing.

## SpaceWarsHex.Godot

Godot engine implementation of the game.

## SpaceWarsHex.Tests

Testing of game features that require the game engine, like HexVector to Vector math.