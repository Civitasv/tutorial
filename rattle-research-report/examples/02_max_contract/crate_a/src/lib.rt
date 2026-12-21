// Copyright 2026 Anthropic PBC
// SPDX-License-Identifier: Apache-2.0

//! The bottom crate. `best` calls back into crates that don't exist yet.

use core::marker::Model;

pub trait Score {
    ghost value: { Self → ℕ };

    fn score(&self) -> u8
        ensures { result ≡ value self.now };
}

pub fn best<T: Score>(x: &T, y: &T) -> u8
    ensures { result ≡ specs.larger (T-Score.value x.now) (T-Score.value y.now) }
    total_if { T-Score.score-total_if this-call x × T-Score.score-total_if this-call y }
    panics_only_if { T-Score.score-allows this-call x panic ⊎ T-Score.score-allows this-call y panic }
{
    max(x.score(), y.score())
}

#[inline]
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}

#[derive(Drop)]
#[total]
pub struct Tally {
    count: u8,
}

impl Model for Tally {
    ghost Value = { ℕ };
    ghost Tally = { λ count. count };
}

impl Tally {
    #[total]
    pub fn new(count: u8) -> Tally
        ensures { result ≡ count }
    {
        Tally { count }
    }

    #[total]
    pub fn count(&self) -> u8
        ensures { result ≡ self.now }
    {
        self.count
    }
}

#[total]
pub async fn ready(x: u8) -> u8
    ensures { result ≡ x }
{
    pause().await;
    x
}

#[total]
async fn pause() {}
