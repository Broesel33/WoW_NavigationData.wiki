# World of Warcraft - Navigation Data 

## Overview 

This repository provedes up-to-date navigation data for World of Warcraft.

## What is navigation data? 

The navigation data consists out of two layers: 
- Physical layer (NavData.lua) 
- Logical layer (LogicalTargets.lua and DynTargets.lua) 

Each layer is a collection of waypoints (coordinates X/Y/Z) standing for an unique visitable waypoint in the world and a garantied walkable connection between two waypoints. X and Y are always set, however, Z is only set in all physical waypoints as well as in logical waypoints (where available).

The physical layer garanties at least 95 % reachability to every zone by walking reachable terrain.

The logical layer binds all known spawns of NPCs, Mobs, objects, herbs, ... into the physical layer.

The dynamic targets bind all known portals, ships, elevaters, ... on the physical layer. 

## What is it for? 

The navigation data is used by addons for the blind community to allow as much self-playing as possible. 
Currently WowVision is using the data.

## Supported versions 

Currently the following WoW version are supported:

- WoW Forever 

and will kept up to date. 

## Restrictions 

Dungeons are not included, only the dungeon portals. 

## Bugs / issues 

Please feel free to send me bugs / problems / issues you've found.